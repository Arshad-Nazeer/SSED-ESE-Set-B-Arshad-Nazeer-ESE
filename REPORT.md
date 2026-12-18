# SSED (AI316B) End-Semester Examination — Set B Report

**Task:** Containerization, Kubernetes Deployment, and Monitoring of an Online Food Ordering System  
**Student Name:** Arshad Nazeer  
**University Roll No:** 202401100400051  
**Programme:** B. Tech.  
**Branch:** CSE(AIML)  
**Section:** A  
**Year:** IIIrd  
**Forked GitHub Repository URL:** `https://github.com/Arshad-Nazeer/SSED-ESE-Set-B-Arshad-Nazeer-ESE/tree/newbranch`  
**Repository Branch:** `newbranch`  
**Pull Request URL:** `https://github.com/atindeRR/SSED-ESE-Set-B/pull/183`  
**Docker Hub Images:**
- Backend: `arshadnazeer/food-backend:1.0` (`https://hub.docker.com/r/arshadnazeer/food-backend`)
- Frontend: `arshadnazeer/food-frontend:1.0` (`https://hub.docker.com/r/arshadnazeer/food-frontend`)

---

## Q1. Containerization and Kubernetes Deployment

### 1.1 Source Code & Configuration Changes
- [`backend/src/main/resources/application.properties`](backend/src/main/resources/application.properties): Enabled `management.metrics.distribution.percentiles-histogram.http.server.requests=true` alongside `health,info,prometheus` exposure so Micrometer exports `http_server_requests_seconds_bucket` histograms.
- [`backend/src/main/java/edu/lab/food/MenuController.java`](backend/src/main/java/edu/lab/food/MenuController.java): Added optional `?delayMs=` parameter on `/api/menu` and `/api/error-test` endpoint to support controlled latency and 5xx error monitoring verification.
- [`backend/Dockerfile`](backend/Dockerfile): Multi-stage build using `maven:3.9-eclipse-temurin-17` (build) and `eclipse-temurin:17-jre-alpine` (runtime).
- [`frontend/Dockerfile`](frontend/Dockerfile): Multi-stage build using `node:20-alpine` (`ng build --configuration production` outputting to `dist/food-ui/browser`) and `nginx:1.27-alpine` serving static assets and proxying `/api/` and `/actuator/` to `http://backend:8080`.

### 1.2 Docker Build & Push Commands
```powershell
docker build -t arshadnazeer/food-backend:1.0 ./backend
docker build -t arshadnazeer/food-frontend:1.0 ./frontend
docker push arshadnazeer/food-backend:1.0
docker push arshadnazeer/food-frontend:1.0
```

### 1.3 Kubernetes Manifests (`k8s/`)
| File | Resource(s) | Purpose |
|---|---|---|
| [`k8s/00-namespace.yaml`](k8s/00-namespace.yaml) | `Namespace/food-ordering` | Isolates application resources |
| [`k8s/01-configmap.yaml`](k8s/01-configmap.yaml) | `ConfigMap/food-config` | Non-sensitive DB host, port, name, JDBC URL |
| [`k8s/02-secret.yaml`](k8s/02-secret.yaml) | `Secret/food-secret` | MySQL credentials (`MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_ROOT_PASSWORD`) |
| [`k8s/03-database-pvc.yaml`](k8s/03-database-pvc.yaml) | `PersistentVolumeClaim/mysql-pvc` | `1Gi` `ReadWriteOnce` storage on default `standard` StorageClass |
| [`k8s/04-database.yaml`](k8s/04-database.yaml) | `Deployment/mysql`, `Service/mysql` | MySQL 8.0 (`ClusterIP:3306`) with PVC mount and `mysqladmin ping` readiness probe |
| [`k8s/05-backend.yaml`](k8s/05-backend.yaml) | `Deployment/backend`, `Service/backend` | Spring Boot API (`ClusterIP:8080`), resource limits, `/health` liveness & readiness probes |
| [`k8s/06-frontend.yaml`](k8s/06-frontend.yaml) | `Deployment/frontend`, `Service/frontend` | Angular + Nginx UI (`NodePort:30080`), resource limits, `/` readiness probe |
| [`k8s/07-ingress.yaml`](k8s/07-ingress.yaml) | `Ingress/food-ordering-ingress` | HTTP ingress routing `food.local` -> `frontend:80` |

### 1.4 Deployment & Verification Commands
```powershell
kubectl apply -f k8s/
kubectl rollout status deployment/mysql deployment/backend deployment/frontend -n food-ordering
kubectl get pods,svc,pvc,ingress -n food-ordering
```

**Observed Cluster Resources (`food-ordering`):**
- Pods: `mysql`, `backend`, `frontend` — all `1/1 Running`
- Services: `mysql` (`ClusterIP:3306`), `backend` (`ClusterIP:8080`), `frontend` (`NodePort 80:30080`)
- PVC: `mysql-pvc` — `Bound` (`1Gi`, `standard` StorageClass)

**Port-Forward Access & Functional Test (Windows):**
```powershell
kubectl port-forward -n food-ordering svc/frontend 8080:80
```
- UI URL: `http://localhost:8080`
- Menu API (`GET http://localhost:8080/api/menu`):
  ```json
  [{"price":249,"name":"Margherita Pizza","id":1},{"price":129,"name":"Veg Burger","id":2},{"price":199,"name":"Pasta Alfredo","id":3}]
  ```
- Order API (`POST http://localhost:8080/api/orders`):
  ```json
  {"message":"Demo order received","items":[{"id":1,"name":"Margherita Pizza","price":249}],"orderId":"FOOD-1797582628387"}
  ```

---

## Q2. Performance Monitoring, Dashboarding, and Alerting

### 2.1 Monitoring Stack (`k8s/08-monitoring.yaml`, `k8s/09-grafana-dashboard.yaml`)
Deployed into namespace `monitoring`:
- **Prometheus** (`prom/prometheus:v2.54.1`, `NodePort:30090`) configured via [`prometheus/prometheus.yml`](prometheus/prometheus.yml) scraping:
  - `food-ordering-spring` -> `backend.food-ordering.svc.cluster.local:8080/actuator/prometheus` (`UP`)
  - `kube-state-metrics` -> `kube-state-metrics.monitoring.svc.cluster.local:8080/metrics` (`UP`)
- **kube-state-metrics** (`v2.13.0`, `ClusterIP:8080`) providing cluster/pod readiness metrics.
- **Grafana** (`grafana/grafana:11.2.2`, `NodePort:30030`, login `admin` / `admin`) auto-provisioned with Prometheus datasource and dashboard [`grafana/food-ordering-dashboard.json`](grafana/food-ordering-dashboard.json).

**Deployment & Port-Forward Commands:**
```powershell
kubectl get pods,svc -n monitoring
kubectl port-forward -n monitoring svc/prometheus 9090:9090
kubectl port-forward -n monitoring svc/grafana 3000:3000
```
- Prometheus URL: `http://localhost:9090`
- Grafana URL: `http://localhost:3000` (`admin` / `admin`)

### 2.2 PromQL Queries & Observed Results
1. **HTTP Request Rate:**
   ```promql
   sum(rate(http_server_requests_seconds_count[5m]))
   ```
   - *Meaning:* Total per-second rate of HTTP requests across all endpoints and status codes averaged over 5 minutes.
   - *Observed value during load test:* `0.1593925914873488` req/s.

2. **95th Percentile HTTP Response Latency:**
   ```promql
   histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket[5m])))
   ```
   - *Meaning:* Estimates the response time below which 95% of HTTP requests completed over the last 5 minutes using Micrometer histogram buckets (`le`).
   - *Observed value during `?delayMs=1200` test:* `1.0926882131677966` seconds.

3. **HTTP 5xx Response Rate:**
   ```promql
   sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
   ```
   - *Meaning:* Per-second rate of server-side HTTP `5xx` errors over the last 5 minutes.
   - *Observed value during `/api/error-test` test:* `0.01008409433324109` req/s.

4. **Backend Pod Readiness:**
   ```promql
   sum(kube_pod_status_ready{namespace="food-ordering",condition="true",pod=~"backend.*"})
   ```
   - *Observed value:* `1` (Ready).

### 2.3 Grafana Dashboard (`Food Ordering Application Performance`)
Exported in [`grafana/food-ordering-dashboard.json`](grafana/food-ordering-dashboard.json) with 4 panels:
1. **HTTP Request Rate** (Time series, `reqps`)
2. **95th Percentile HTTP Response Latency** (Time series, `s`)
3. **HTTP 5xx Response Rate** (Time series, `reqps`)
4. **Backend Pod Readiness** (Stat panel: `1 = Ready`, `0 = Not Ready`)

### 2.4 Grafana Alert Rule (`High p95 HTTP Response Latency`)
Defined in [`grafana/alert-rule.json`](grafana/alert-rule.json) (folder: `Food Ordering Alerts`, rule UID: `eg7mnzijosv0gd`):
- **Query A (p95 latency):** `histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket[5m])))`
- **Query B (minimum traffic guard):** `sum(rate(http_server_requests_seconds_count[5m]))`
- **Alert Condition (`C`):** `$A > 1 && $B > 0.01`
- **Pending Period (`for`):** `2m` (fires only when p95 latency > 1s for 2 consecutive minutes)
- **No-Data / False-Alert Prevention:** `noDataState: OK` combined with minimum-traffic check `$B > 0.01` prevents false alerts or `NaN` triggers during zero-traffic idle periods.

**Controlled Test Commands (Trigger Latency & 5xx Metrics):**
```powershell
# Normal traffic
1..5 | ForEach-Object { Invoke-RestMethod "http://localhost:8080/api/menu" | Out-Null }

# Controlled >1s latency for alert testing (run periodically for ~2 minutes to transition Pending -> Firing)
1..15 | ForEach-Object { Invoke-RestMethod "http://localhost:8080/api/menu?delayMs=1500" | Out-Null; Start-Sleep -Seconds 8 }

# Controlled 5xx traffic
1..3 | ForEach-Object { try { Invoke-RestMethod "http://localhost:8080/api/error-test" } catch {} }
```

---

## Screenshots Checklist (Place files in `screenshots/`)
1. `screenshots/01-dockerhub-images.png` — Docker Hub repository showing `arshadnazeer/food-backend:1.0` and `arshadnazeer/food-frontend:1.0`.
2. `screenshots/02-k8s-resources.png` — Terminal output of `kubectl get pods,svc,pvc -n food-ordering` and `kubectl get pods,svc -n monitoring`.
3. `screenshots/03-frontend-order.png` — Browser at `http://localhost:8080` showing Campus Eats menu and `Demo order received — FOOD-...`.
4. `screenshots/04-actuator-prometheus.png` — `http://localhost:8080/actuator/prometheus` showing `http_server_requests_seconds_bucket` metrics.
5. `screenshots/05-prometheus-targets.png` — Prometheus UI (`http://localhost:9090/targets`) showing `food-ordering-spring` and `kube-state-metrics` as `UP`.
6. `screenshots/06-promql-queries.png` — Prometheus Graph (`http://localhost:9090/graph`) showing the 3 PromQL query outputs.
7. `screenshots/07-grafana-dashboard.png` — Grafana (`http://localhost:3000`) showing `Food Ordering Application Performance` with all 4 panels populated.
8. `screenshots/08-grafana-alert.png` — Grafana Alerting showing `High p95 HTTP Response Latency` rule configuration and evaluation state.
9. `screenshots/09-github-pr.png` — GitHub Pull Request page from `Arshad-Nazeer/SSED-ESE-Set-B-Arshad-Nazeer-ESE` (`newbranch`) to the instructor repository.
