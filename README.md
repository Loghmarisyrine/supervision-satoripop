# Plateforme de supervision — Stage DevOps Satoripop

Pile d'observabilité : Prometheus + Grafana + node_exporter, supervisant un parc de 2 VM.

## Lancer la stack
```bash
docker compose up -d
```

Prometheus : http://<IP_supervision>:9090
Grafana : http://<IP_supervision>:3000

## Architecture
- supervision (192.168.56.10) : Prometheus + Grafana
- noeud-01 (192.168.56.11) : node_exporter
- noeud-02 (192.168.56.12) : node_exporter
