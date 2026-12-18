# SSED-ESE-Set-B - Online Food Ordering Deployment & Monitoring

- Repository: https://github.com/UrviGupta8124/SSED-ESE-Set-B
- Docker Hub Images: urvigupta163/food-backend:1.0.0, urvigupta163/food-frontend:1.0.0
- Namespace: food-ordering

## Artifacts Included
- backend/Dockerfile & frontend/Dockerfile: Multi-stage builds (commit 6c99201)
- k8s/00-namespace.yaml .. k8s/07-ingress.yaml: Namespace, ConfigMap, Secret, PVC, Deployments, Services, Ingress (commit 38fa13b)
- monitoring/prometheus-config.yaml: Scrape job targeting backend in food-ordering on /actuator/prometheus
- monitoring/grafana-dashboard-food-ordering.json: Dashboard "Food Ordering Application Performance" + alert rule metadata (> 1s p95 for 2m with minimum-traffic guard)
- monitoring/promql-queries.md: Required PromQL queries and interpretations

## Environment & Verification Note
- Static YAML validation passed (YAML OK) and Git working tree is clean on master.
- Live kind/kubectl deployment and live Prometheus/Grafana screenshots were blocked during the exam by a Docker Desktop daemon.json SIGBUS crash and missing WSL CLI integration.

## Reproduction Commands
kind create cluster --name ssed-lab
kubectl apply -f k8s/
kubectl get pods,svc,pvc,ingress -n food-ordering
