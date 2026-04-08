# 📊 SRE Observability Stack

> Prometheus + Thanos + Grafana + Datadog APM. Used to achieve
> **45% MTTR reduction** and **52% false-positive reduction** at Canadian Tire.

## SLO Framework (Golden Signals)
| Signal | Metric | SLO |
|--------|--------|-----|
| Latency | p99 request duration | < 500ms |
| Errors | 5xx rate | < 1% |
| Saturation | CPU/memory | < 80% |
| Availability | Uptime | 99.99% |

## Quick Start
```bash
helm upgrade --install observability helm/charts/observability-stack \
  --namespace monitoring --create-namespace
```
