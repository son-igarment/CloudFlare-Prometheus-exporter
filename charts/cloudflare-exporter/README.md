# CloudFlare Prometheus Exporter Helm Chart

**Author: Pham Le Ngoc Son**

---

## Description

A Helm chart for deploying [cloudflare-exporter](https://github.com/phamlengocson/cloudflare-exporter) on Kubernetes.

## Installation

```bash
helm repo add cloudflare-exporter https://phamlengocson.github.io/cloudflare-exporter/
helm install cloudflare-exporter cloudflare-exporter/cloudflare-exporter
```

## Configuration

The following table lists the configurable parameters of the Cloudflare-exporter chart and their default values.

| Parameter | Description | Default |
| ------------------------ | ----------------------- | -------------- |
| `replicaCount` | Number of replicas | `1` |
| `image.repository` | Image repository | `"ghcr.io/phamlengocson/cloudflare_exporter"` |
| `image.pullPolicy` | Image pull policy | `"Always"` |
| `image.tag` | Image tag override | `""` |
| `env` | Environment variables | `[]` |
| `secretRef` | The name of a secret with environment variables | `""` |
| `imagePullSecrets` | Image pull secrets | `[]` |
| `nameOverride` | Name override | `""` |
| `fullnameOverride` | Full name override | `""` |
| `podAnnotations` | Pod annotations | `{}` |
| `podSecurityContext` | Pod security context | `{}` |
| `securityContext` | Container security context | `{}` |
| `service.type` | Service type | `"ClusterIP"` |
| `service.port` | Service port | `8080` |
| `service.annotations.prometheus.io/probe` | Prometheus probe annotation | `"true"` |
| `serviceAccount.enabled` | Enable service account | `false` |
| `serviceAccount.annotations` | Service account annotations | `{}` |
| `serviceAccount.name` | Service account name | `""` |
| `serviceMonitor.enabled` | Enable ServiceMonitor | `false` |
| `serviceMonitor.namespace` | ServiceMonitor namespace | `""` |
| `serviceMonitor.labels` | ServiceMonitor labels | `{}` |
| `serviceMonitor.interval` | Scrape interval | `"30s"` |
| `serviceMonitor.telemetryPath` | Metrics path | `"/metrics"` |
| `serviceMonitor.timeout` | Scrape timeout | `"10s"` |
| `serviceMonitor.relabelings` | Relabeling configs | `[]` |
| `serviceMonitor.targetLabels` | Target labels | `[]` |
| `serviceMonitor.metricRelabelings` | Metric relabeling configs | `[]` |
| `resources` | Resource requests/limits | `{}` |
| `nodeSelector` | Node selector | `{}` |
| `tolerations` | Tolerations | `[]` |
| `affinity` | Affinity rules | `{}` |

## License

Copyright 2026 Pham Le Ngoc Son. Licensed under the Apache License 2.0.
