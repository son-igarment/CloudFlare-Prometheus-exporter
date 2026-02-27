# CloudFlare Prometheus Exporter

**Author: Pham Le Ngoc Son**

Prometheus exporter thu thap va xuat du lieu tu Cloudflare Analytics Dashboard, ho tro giam sat theo tung zone va Cloudflare Workers.

---

## Gioi thieu

CloudFlare Prometheus Exporter la mot cong cu duoc viet bang Go, cho phep thu thap cac chi so (metrics) tu Cloudflare thong qua GraphQL API va xuat chung theo dinh dang Prometheus. Cong cu nay giup ban giam sat hieu suat website, luu luong truy cap, bao mat va nhieu chi so khac tu Cloudflare mot cach chi tiet.

### Tinh nang chinh

- Thu thap metrics theo tung zone (ten mien) cua Cloudflare
- Ho tro giam sat Cloudflare Workers (CPU, duration, requests, errors)
- Thu thap metrics theo Colocation (data center) cua Cloudflare
- Giam sat Load Balancer (pool health, requests)
- Theo doi Firewall events (WAF, custom rules)
- Giam sat Logpush jobs (account va zone level)
- Thu thap R2 Storage metrics (dung luong, operations)
- Giam sat Custom Hostnames (so luong, quota)
- Ho tro Health Check events
- Tu dong phat hien va giam sat tat ca cac zone trong tai khoan
- Ho tro loc zone cu the hoac loai tru zone khong mong muon
- Co che tu dong xoa metrics het han (expired metrics cleanup)
- Ho tro pprof profiling de debug hieu suat

## Grafana Dashboard

![Dashboard](https://i.ibb.co/HDsqDF1/cf-exporter.png)

Dashboard Grafana co san tai: <https://grafana.com/grafana/dashboards/13133>

## Xac thuc (Authentication)

Cong cu ho tro hai phuong thuc xac thuc voi Cloudflare API:

### Phuong thuc 1: API Token (Khuyen nghi)

Day la phuong thuc xac thuc duoc khuyen nghi vi ban co the gioi han quyen truy cap cu the.

**Cac quyen can thiet:**

| Quyen | Muc dich |
|-------|----------|
| `Zone/Analytics:Read` | Doc metrics cap zone |
| `Account/Account Analytics:Read` | Doc metrics cua Workers |
| `Account/Account Settings:Read` | Liet ke tai khoan de thu thap Workers |
| `Zone/Firewall Services:Read` | Lay ten rule cho metric `cloudflare_zone_firewall_events_count` |
| `Account/Account Rulesets:Read` | Lay ten rule cap account cho metric firewall |
| `Account/Load Balancing: Monitors and Pools:Read` | Lay trang thai health cua pool origin |

De su dung phuong thuc nay, chi can thiet lap bien moi truong `CF_API_TOKEN`.

[Tao nhanh API Token tai day](https://dash.cloudflare.com/profile/api-tokens?permissionGroupKeys=%5B%7B%22key%22%3A%22account_analytics%22%2C%22type%22%3A%22read%22%7D%2C%7B%22key%22%3A%22account_settings%22%2C%22type%22%3A%22read%22%7D%2C%7B%22key%22%3A%22analytics%22%2C%22type%22%3A%22read%22%7D%2C%7B%22key%22%3A%22firewall_services%22%2C%22type%22%3A%22read%22%7D%5D&name=Cloudflare+Exporter&accountId=*&zoneId=all)

### Phuong thuc 2: Email + API Key

Su dung `Global API Key` tu Cloudflare dashboard. **Luu y:** Key nay co quyen ghi (write) vao tat ca tai nguyen Cloudflare.

De su dung phuong thuc nay, thiet lap ca hai bien `CF_API_KEY` va `CF_API_EMAIL`.

## Cau hinh

Cong cu co the duoc cau hinh thong qua bien moi truong (environment variables) hoac command-line flags.

### Bang cau hinh chi tiet

| Bien moi truong | Mo ta | Gia tri mac dinh |
|-----------------|-------|------------------|
| `CF_API_EMAIL` | Email tai khoan Cloudflare | *(bat buoc neu dung API Key)* |
| `CF_API_KEY` | API Key (phai di kem `CF_API_EMAIL`) | *(bat buoc neu khong dung Token)* |
| `CF_API_TOKEN` | API Token (khuyen nghi) | *(bat buoc neu khong dung Key+Email)* |
| `CF_ZONES` | Danh sach zone ID can giam sat, phan cach bang dau phay. Neu khong dat, tat ca zone se duoc giam sat | `""` |
| `CF_EXCLUDE_ZONES` | Danh sach zone ID can loai tru, phan cach bang dau phay | `""` |
| `CF_TIMEOUT` | Thoi gian timeout cho request toi Cloudflare | `20s` |
| `LISTEN` | Dia chi va port lang nghe | `:8080` |
| `METRICS_PATH` | Duong dan endpoint metrics | `/metrics` |
| `SCRAPE_INTERVAL` | Khoang thoi gian giua cac lan thu thap du lieu | `1m` |
| `SCRAPE_DELAY` | Dich cua so thoi gian ve truoc de tranh du lieu chua san sang | `4m` |
| `METRICS_DENYLIST` | Danh sach metrics khong muon xuat, phan cach bang dau phay | `""` |
| `METRICS_ALLOWLIST` | Danh sach metrics duy nhat duoc xuat (khong dung chung voi denylist) | `""` |
| `ENABLE_PPROF` | Bat endpoint profiling tai `/debug/pprof/`. Chi nen dung khi debug | `false` |
| `LOG_LEVEL` | Muc do log: `error`, `warn`, `info`, `debug` | `info` |

### Command-line flags tuong ung

```
  -cf_api_email=""          Email Cloudflare, dung kem voi cf_api_key
  -cf_api_key=""            API key Cloudflare, dung kem voi cf_api_email
  -cf_api_token=""          API token Cloudflare (khuyen nghi)
  -cf_zones=""              Danh sach zone ID, phan cach bang dau phay
  -cf_exclude_zones=""      Danh sach zone ID loai tru, phan cach bang dau phay
  -cf_timeout=20s           Timeout cho request Cloudflare
  -listen=":8080"           Dia chi lang nghe (mac dinh :8080)
  -metrics_path="/metrics"  Duong dan metrics (mac dinh /metrics)
  -scrape_interval=1m       Khoang thoi gian thu thap (mac dinh 1 phut)
  -scrape_delay=4m          Dich cua so thoi gian ve truoc (mac dinh 4 phut)
  -metrics_denylist=""       Danh sach metrics khong xuat
  -metrics_allowlist=""      Danh sach metrics duoc phep xuat
  -enable_pprof=false       Bat profiling endpoints
  -log_level="info"         Muc log (error, warn, info, debug)
```

## Danh sach Metrics

### Zone Metrics

| Metric | Mo ta |
|--------|-------|
| `cloudflare_zone_requests_total` | Tong so request cho moi zone |
| `cloudflare_zone_requests_cached` | So request duoc cache cho moi zone |
| `cloudflare_zone_requests_ssl_encrypted` | So request duoc ma hoa SSL |
| `cloudflare_zone_requests_content_type` | So request theo loai noi dung |
| `cloudflare_zone_requests_country` | So request theo quoc gia |
| `cloudflare_zone_requests_status` | So request theo HTTP status code |
| `cloudflare_zone_requests_status_v2` | So request theo HTTP status (adaptive groups) |
| `cloudflare_zone_requests_browser_map_page_views_count` | So luot xem trang HTML thanh cong |
| `cloudflare_zone_requests_origin_status_country_host` | So request khong cache theo origin status, quoc gia, host |
| `cloudflare_zone_requests_status_country_host` | So request theo edge status, quoc gia, host |
| `cloudflare_zone_bandwidth_total` | Tong bang thong moi zone (bytes) |
| `cloudflare_zone_bandwidth_cached` | Bang thong da cache moi zone (bytes) |
| `cloudflare_zone_bandwidth_ssl_encrypted` | Bang thong ma hoa moi zone (bytes) |
| `cloudflare_zone_bandwidth_content_type` | Bang thong theo loai noi dung |
| `cloudflare_zone_bandwidth_country` | Bang thong theo quoc gia |
| `cloudflare_zone_threats_total` | Tong so moi de doa moi zone |
| `cloudflare_zone_threats_country` | Moi de doa theo quoc gia |
| `cloudflare_zone_threats_type` | Moi de doa theo loai |
| `cloudflare_zone_pageviews_total` | Tong luot xem trang moi zone |
| `cloudflare_zone_uniques_total` | Tong luot truy cap duy nhat moi zone |
| `cloudflare_zone_firewall_events_count` | So su kien firewall (WAF, custom rules) |
| `cloudflare_zone_health_check_events_origin_count` | So su kien health check theo origin |

### Colocation Metrics

| Metric | Mo ta |
|--------|-------|
| `cloudflare_zone_colocation_visits` | Tong luot truy cap theo colocation (data center) |
| `cloudflare_zone_colocation_edge_response_bytes` | Bytes phan hoi tai edge theo colocation |
| `cloudflare_zone_colocation_requests_total` | Tong request theo colocation |

### Worker Metrics

| Metric | Mo ta |
|--------|-------|
| `cloudflare_worker_requests_count` | So request gui toi worker theo script |
| `cloudflare_worker_errors_count` | So loi theo script worker |
| `cloudflare_worker_cpu_time` | Phan vi thoi gian CPU theo script (P50, P75, P99, P999) |
| `cloudflare_worker_duration` | Phan vi thoi gian thuc thi theo script (GB*s) |
| `cloudflare_worker_deployments` | Ty le phien ban deployment |
| `cloudflare_zone_worker_requests_status` | So request xu ly boi worker theo zone va script |

### Load Balancer Metrics

| Metric | Mo ta |
|--------|-------|
| `cloudflare_zone_pool_health_status` | Trang thai suc khoe cua pool (1 = healthy, 0 = unhealthy) |
| `cloudflare_zone_pool_requests_total` | Tong request theo pool |
| `cloudflare_pool_origin_health_status` | Trang thai suc khoe origin cua pool |

### Logpush Metrics

| Metric | Mo ta |
|--------|-------|
| `cloudflare_logpush_failed_jobs_account_count` | So logpush job that bai cap account |
| `cloudflare_logpush_failed_jobs_zone_count` | So logpush job that bai cap zone |

### R2 Storage Metrics

| Metric | Mo ta |
|--------|-------|
| `cloudflare_r2_storage_total_bytes` | Tong dung luong R2 Storage |
| `cloudflare_r2_storage_bytes` | Dung luong R2 theo bucket |
| `cloudflare_r2_operation_count` | So luong thao tac R2 theo bucket va loai thao tac |

### Custom Hostnames Metrics

| Metric | Mo ta |
|--------|-------|
| `cloudflare_zone_custom_hostnames_total` | Tong so custom hostnames duoc cau hinh |
| `cloudflare_account_custom_hostnames_quota_allocated` | Quota custom hostnames duoc cap phat |
| `cloudflare_account_custom_hostnames_quota_used` | Quota custom hostnames da su dung |

## Trien khai

### Docker

#### Chay voi API Token (khuyen nghi)

```bash
docker run --rm -p 8080:8080 \
  -e CF_API_TOKEN=${CF_API_TOKEN} \
  ghcr.io/phamlengocson/cloudflare_exporter
```

#### Chay voi Email + API Key

```bash
docker run --rm -p 8080:8080 \
  -e CF_API_KEY=${CF_API_KEY} \
  -e CF_API_EMAIL=${CF_API_EMAIL} \
  ghcr.io/phamlengocson/cloudflare_exporter
```

#### Cau hinh zone cu the va port

```bash
docker run --rm -p 8081:8081 \
  -e CF_API_TOKEN=${CF_API_TOKEN} \
  -e CF_ZONES=zoneid1,zoneid2,zoneid3 \
  -e LISTEN=:8081 \
  ghcr.io/phamlengocson/cloudflare_exporter
```

#### Xem huong dan

```bash
docker run --rm ghcr.io/phamlengocson/cloudflare_exporter --help
```

### Build Docker Image

Du an su dung [ko](https://ko.build/) de build image da nang (multi-arch) nhanh chong.

```bash
# Build local
KO_DOCKER_REPO=ko.local ko build .

# Build va push len registry
KO_DOCKER_REPO=ghcr.io/phamlengocson/cloudflare-exporter ko build .
```

### Helm Chart (Kubernetes)

```bash
helm repo add cloudflare-exporter https://phamlengocson.github.io/cloudflare-exporter/
helm install cloudflare-exporter cloudflare-exporter/cloudflare-exporter
```

Xem chi tiet cau hinh Helm chart tai [charts/cloudflare-exporter/README.md](charts/cloudflare-exporter/README.md).

## Phat trien (Development)

### Yeu cau

- Go 1.25+
- goimports: `go install golang.org/x/tools/cmd/goimports@latest`
- golangci-lint: `go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest`

### Cac lenh Makefile

| Lenh | Mo ta |
|------|-------|
| `make help` | Hien thi tat ca cac lenh co san |
| `make fmt` | Format ma Go bang `go fmt` va `goimports` |
| `make fmt-check` | Kiem tra dinh dang ma (CI) |
| `make lint` | Chay golangci-lint kiem tra chat luong ma |
| `make vet` | Chay `go vet` kiem tra ma |
| `make check` | Chay tat ca kiem tra (fmt-check + lint) |
| `make build` | Build binary (chay check truoc) |
| `make unit-tests` | Chay unit tests |
| `make test` | Chay end-to-end tests |
| `make pr-tests` | Chay toan bo test suite cho PR/release |
| `make clean` | Xoa cac file build tam thoi |

### Quy trinh phat trien thong thuong

```bash
# Format ma va build
make fmt && make build

# Chay tat ca kiem tra chat luong ma
make check

# Xoa va build lai
make clean build

# Chay unit tests
make unit-tests

# Chay toan bo test truoc khi tao PR
make pr-tests
```

## Kien truc du an

```
cloudflare-exporter/
├── main.go              # Diem vao chinh, cau hinh CLI, khoi tao HTTP server
├── cloudflare.go        # Giao tiep voi Cloudflare API (REST + GraphQL)
├── graphql.go           # GraphQL client tu xay dung
├── metrics.go           # Dinh nghia va thu thap tat ca Prometheus metrics
├── prometheus.go        # He thong theo doi metrics voi tu dong xoa het han
├── metrics_test.go      # Unit tests cho he thong metrics
├── Makefile             # Cac lenh build, test, lint
├── go.mod               # Go module dependencies
├── go.sum               # Go module checksums
├── charts/              # Helm chart cho Kubernetes
│   └── cloudflare-exporter/
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
├── .github/             # GitHub Actions workflows
│   └── workflows/
│       ├── golangci-lint.yml
│       ├── release-docker.yaml
│       ├── release-charts.yaml
│       └── chart-lint-test.yaml
└── tests/               # E2E test configurations
```

## Cong nghe su dung

| Cong nghe | Muc dich |
|-----------|----------|
| **Go** | Ngon ngu lap trinh chinh |
| **Cloudflare GraphQL API** | Thu thap du lieu analytics |
| **Cloudflare Go SDK v4** | Tuong tac voi Cloudflare REST API |
| **Prometheus Client Go** | Xuat metrics theo chuan Prometheus |
| **Cobra + Viper** | Quan ly CLI va cau hinh |
| **Logrus** | Structured logging |
| **ko** | Build container image da nang |
| **Helm** | Trien khai tren Kubernetes |
| **GitHub Actions** | CI/CD tu dong |

## License

Copyright 2026 Pham Le Ngoc Son. Licensed under the Apache License 2.0.

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

Xem chi tiet tai [LICENSE](LICENSE).

```
Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    https://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```
