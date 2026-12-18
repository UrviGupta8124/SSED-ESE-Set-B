# Online Food Ordering System – Kubernetes Deployment & Monitoring

## Project Overview
Deployment and monitoring of an Online Food Ordering application using Docker, Kubernetes, Prometheus and Grafana.

**Kubernetes Namespace:** `food-ordering`

## 1. Docker Images

The following images are available on Docker Hub:

- Backend: `urvigupta8124/backend:1.0.2`
- Frontend: `urvigupta8124/frontend:1.0.0`

Both applications use multi-stage Dockerfiles.

## 2. Project Structure

- `backend/` – Spring Boot application, Dockerfile and application configuration.
- `frontend/` – Angular application, Dockerfile and Nginx configuration.
- `k8s/` – Namespace, ConfigMap, Secret, MySQL PVC, Deployments, Services and Ingress.
- `monitoring/` – Prometheus configuration, RBAC, deployment and Grafana dashboard JSON.
- `prometheus/` – Prometheus configuration file.
- `monitoring/promql-queries.md` – Required PromQL queries.

## 3. Kubernetes Deployment

Create the Kubernetes resources:

```bash
kubectl apply -f k8s/
```

Verify the application:

```bash
kubectl get pods -n food-ordering
kubectl get services -n food-ordering
kubectl get pvc -n food-ordering
```

The application includes:
- Angular frontend exposed through NodePort.
- Spring Boot backend exposed through ClusterIP.
- MySQL database with persistent storage.
- ConfigMap and Secret for configuration.
- Backend liveness and readiness probes.
- CPU and memory requests and limits.

## 4. Monitoring Setup

Prometheus configuration and deployment files are available in `monitoring/`.

Prometheus scrapes the backend metrics endpoint:

`/actuator/prometheus`

The backend exposes Spring Boot Actuator and Micrometer Prometheus metrics.

Grafana dashboard:

**Food Ordering Application Performance**

Dashboard panels:
- HTTP Request Rate
- P95 HTTP Response Latency
- HTTP 5xx Response Rate
- Backend Scrape Availability

## 5. Alert Configuration

Alert name: `FoodBackendHighP95Latency`

Condition:
- P95 HTTP response latency exceeds 1 second.
- Minimum traffic guard is applied.
- Evaluation interval: 1 minute.
- Pending period: 2 minutes.

## 6. Verification

The following were verified during the practical:

- Kubernetes application pods running.
- Frontend accessible.
- Menu API returning data.
- Demo order API responding successfully.
- Backend Prometheus metrics endpoint returning data.
- Prometheus backend target UP.
- Grafana connected successfully to Prometheus.
- Dashboard panels displaying monitoring data.
- Alert rule created successfully.

## 7. Important Note

The Kubernetes Secret contains demonstration credentials for this lab environment. Replace them before using the application outside the practical environment.