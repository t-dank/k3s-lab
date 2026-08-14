# k3s lab
k3d cluster create --config monitoring-cluster.yaml
kubectl apply -f monitoring-dplm.yml
helm repo add grafana https://grafana.github.io/helm-charts
helm install loki grafana/loki-stack --set loki.image.tag=2.9.3
# Grafana UI → Loki datasource → http://loki:3100
