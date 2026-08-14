# k3s lab

Local Kubernetes lab: k3d + Grafana + Prometheus + Loki.

## Rebuild from zero

````bash
k3d cluster create --config monitoring-cluster.yml
kubectl apply -f monitoring-dplm.yml
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
helm install loki grafana/loki-stack --set loki.image.tag=2.9.3
````

Then in Grafana UI: add Loki datasource → `http://loki:3100`

- Grafana: http://grafana.localhost:8080
- Prometheus: http://prometheus.localhost:8080

## Debugging

````bash
kubectl get pods                   # what exists
kubectl logs <pod>                 # what it says (--previous = crashed one)
kubectl describe pod <pod>         # Events section = the reason why
kubectl exec <pod> -- curl <url>   # test from inside
helm list -a                       # all helm releases
````

## Rules

- Never `latest` or `nightly` — always an exact tag from Docker Hub Tags page.
- Not sure a tag exists? Test first: `docker pull image:tag`

