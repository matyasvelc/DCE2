# Skladová evidence (Inventory Tracker) – Kubernetes / Minikube

2. etapa: aplikace z 1. etapy ([DCE1](https://github.com/matyasvelc/DCE1), Docker Compose) převedená pod Kubernetes
a zprovozněná lokálně v Minikube.

Třívrstvá aplikace pro správu skladu: **frontend** (Flask + Jinja) → **backend REST API** (Flask + SQLAlchemy, gunicorn)
→ **PostgreSQL**. Inicializaci schématu dělá jednorázový **setup** `Job`.

```
                         namespace: inventory
 browser ──► Service frontend ──► Service backend ──► Service postgresqldb
  (NodePort 30080)   (1 pod)        (ClusterIP, 2 pody)   (ClusterIP, 1 pod) ── PVC db-data
                                          ▲                     ▲
                                          │                     │
                                          └──── Job setup (jednorázově: schéma + seed)
```

## Převod Docker Compose → Kubernetes

| Docker Compose (DCE1) | Kubernetes (`k8s/`) |
|---|---|
| `.env` (parametry) | `ConfigMap inventory-config` + `Secret inventory-secret` (`01-config.yaml`) |
| služba `postgresqldb` + named volume `db-data` | `Deployment` + `Service postgresqldb` + `PersistentVolumeClaim db-data` (`02-postgresqldb.yaml`) |
| služba `setup` (`restart: "no"`) | `Job setup` (`03-setup-job.yaml`) |
| služba `backend`, `depends_on: setup` | `Deployment` (2 repliky) + `Service backend`; init kontejner čeká, než setup vytvoří schéma (`04-backend.yaml`) |
| služba `frontend`, port `8080:5000` | `Deployment` + `Service frontend` typu `NodePort` 30080 (`05-frontend.yaml`) |
| `healthcheck` | `readinessProbe` / `livenessProbe` (`/health/ready`, `/health/live`, `pg_isready`) |
| sítě `frontend_network` / `backend_network` | komunikace přes `Service` DNS jména v namespace `inventory` |

Používají se hotové obrazy z Docker Hubu z 1. etapy:

| Služba | Obraz |
|---|---|
| backend | `docker.io/mvelc/inventory-backend:latest` |
| frontend | `docker.io/mvelc/inventory-frontend:latest` |
| setup | `docker.io/mvelc/inventory-setup:latest` |
| postgresqldb | `postgres:17` |

## Struktura

```
k8s/                         # Kubernetes manifesty (tato etapa)
├── kustomization.yaml       # seznam manifestů pro `kubectl apply -k`
├── 00-namespace.yaml
├── 01-config.yaml           # ConfigMap + Secret
├── 02-postgresqldb.yaml     # PVC + Deployment + Service
├── 03-setup-job.yaml        # Job (schéma + ukázková data)
├── 04-backend.yaml          # Deployment + Service
└── 05-frontend.yaml         # Deployment + Service (NodePort)
.devcontainer/               # zdrojové kódy, Dockerfily a docker-compose z 1. etapy
```

## Spuštění v Minikube

Potřeba: Docker, [Minikube](https://minikube.sigs.k8s.io/) a `kubectl`.

```bash
git clone https://github.com/matyasvelc/DCE2.git
cd DCE2
minikube start --driver=docker
kubectl apply -k k8s/
```

Počkat, až vše naběhne (stažení obrazů trvá při prvním spuštění pár minut):

```bash
kubectl -n inventory wait --for=condition=complete job/setup --timeout=300s
kubectl -n inventory rollout status deploy/backend
kubectl -n inventory rollout status deploy/frontend
```

### Přístup k aplikaci

```bash
kubectl -n inventory port-forward svc/frontend 8080:5000
```

Webové UI pak běží na <http://localhost:8080>.

Alternativně přes NodePort: `minikube service frontend -n inventory` (otevře prohlížeč; na Windows/macOS s driverem
docker musí terminál zůstat otevřený).

## Ověření funkčnosti

1. **Stav objektů** – `kubectl -n inventory get all,pvc`: pody `postgresqldb`, `backend` (2×), `frontend` jsou
   `Running` a `1/1 READY`, pod jobu `setup` je `Completed`, PVC `db-data` je `Bound`.
2. **Logy setupu** – `kubectl -n inventory logs job/setup` končí řádkem `Database setup finished.`
3. **Webové UI** – <http://localhost:8080> (viz port-forward výše): tabulka s 6 ukázkovými položkami.
4. **API** – v druhém terminálu zpřístupnit backend:
   ```bash
   kubectl -n inventory port-forward svc/backend 8091:5000
   curl localhost:8091/health/ready      # {"database": "UP", "status": "UP"}
   curl localhost:8091/items/stats
   curl -X POST localhost:8091/items/1/movements -H 'Content-Type: application/json' \
        -d '{"delta": -5, "reason": "Test"}'
   curl localhost:8091/items/1/movements
   ```
   Pokus o vyskladnění víc kusů, než je skladem, vrátí HTTP 409.
5. **Perzistence** – smazat pod databáze, Kubernetes ho znovu vytvoří a data zůstanou (PVC `db-data`):
   ```bash
   kubectl -n inventory delete pod -l app=postgresqldb
   kubectl -n inventory rollout status deploy/postgresqldb
   ```

Škálování backendu: `kubectl -n inventory scale deploy/backend --replicas=3`.

## Úklid

```bash
kubectl delete -k k8s/        # smaže namespace inventory včetně dat (PVC)
minikube stop
```

## Konfigurace

Parametry jsou v `k8s/01-config.yaml`:

| Klíč | Kde | Význam |
|---|---|---|
| `DB_HOST`, `DB_PORT`, `DB_NAME` | ConfigMap | připojení k DB |
| `DB_USER`, `DB_PASSWORD` | Secret | přístup do DB (i pro inicializaci kontejneru `postgres`) |
| `DB_SEED` | ConfigMap | setup nahraje ukázková data (`true`/`false`) |
| `BACKEND_URL` | ConfigMap | adresa API pro frontend (`http://backend:5000`) |
| `FRONTEND_SECRET_KEY` | Secret | klíč pro session/flash zprávy |
| `DISPLAY_TZ`, `LOG_LEVEL` | ConfigMap | časové pásmo zobrazení, úroveň logování |

Po změně: `kubectl apply -k k8s/` a `kubectl -n inventory rollout restart deploy/backend deploy/frontend`.

## Funkcionalita aplikace

- **CRUD položek** – SKU, název, popis, minimální zásoba, cena.
- **Hlídání limitních zásob** – `OUT_OF_STOCK` (`quantity = 0`), `LOW_STOCK` (`0 < quantity <= min_quantity`),
  jinak `OK`; na frontendu barevné odznaky, souhrnné dlaždice a filtr **K doobjednání**.
- **Auditní log pohybů** – počet kusů se mění jen přes pohyb (naskladnění/vyskladnění) v jedné transakci
  se zamčeným řádkem; záporný stav vrátí HTTP 409.
- **Healthchecky** – `/health/live` (bez DB) a `/health/ready` (ověří DB), použité jako liveness/readiness sondy.

## REST API

| Metoda | Cesta | Popis |
|---|---|---|
| GET | `/health/live` | liveness (bez DB) |
| GET | `/health/ready`, `/health` | readiness (ověří DB), 503 při výpadku |
| GET | `/items?status=OK\|LOW_STOCK\|OUT_OF_STOCK\|REORDER&q=` | seznam položek s filtrem |
| GET | `/items/stats` | počty položek podle stavu |
| GET | `/items/{id}` | detail |
| POST | `/items` | vytvoření (`sku`, `name`, `description`, `quantity`, `min_quantity`, `unit_price`) |
| PUT | `/items/{id}` | úprava (vše kromě `quantity`) |
| DELETE | `/items/{id}` | smazání |
| POST | `/items/{id}/movements` | pohyb `{"delta": -3, "reason": "Výdejka 42"}`; 409 při nedostatku kusů |
| GET | `/items/{id}/movements` | historie pohybů položky |
| GET | `/movements?limit=100` | globální auditní log |

## Sestavení obrazů (pro autora)

Obrazy se sestavují stejně jako v 1. etapě z `.devcontainer/` (`docker compose build setup backend frontend`
a `docker compose push setup backend frontend`, registr a tag v `.devcontainer/.env`).
