# assetcache-exporter

[![Release](https://img.shields.io/github/v/release/woodleighschool/assetcache-exporter?display_name=tag&sort=semver)](https://github.com/woodleighschool/assetcache-exporter/releases/latest)
[![CI](https://github.com/woodleighschool/assetcache-exporter/actions/workflows/ci.yaml/badge.svg?branch=main)](https://github.com/woodleighschool/assetcache-exporter/actions/workflows/ci.yaml)
[![Go](https://img.shields.io/github/go-mod/go-version/woodleighschool/assetcache-exporter?logo=go)](https://github.com/woodleighschool/assetcache-exporter/blob/main/go.mod)
[![License](https://img.shields.io/github/license/woodleighschool/assetcache-exporter)](https://github.com/woodleighschool/assetcache-exporter/blob/main/LICENSE)

Prometheus exporter for Apple Content Caching status and usage on macOS.

## 🚀 Usage

The [macOS package](https://github.com/woodleighschool/assetcache-exporter/releases/latest) installs `/usr/local/bin/assetcache_exporter` and bootstraps its LaunchDaemon. The exporter runs as `_assetcache` on port `9200`.

```yaml
scrape_configs:
  - job_name: assetcache
    static_configs:
      - targets: [cache.example.edu:9200]
```

A Grafana dashboard is available in [`dashboard.json`](dashboard.json).

## ⚙️ Configuration

| Flag                   | Default    | Purpose                            |
| ---------------------- | ---------- | ---------------------------------- |
| `--web.listen-address` | `:9200`    | HTTP listen address                |
| `--web.telemetry-path` | `/metrics` | Metrics path                       |
| `--collector.timeout`  | `5s`       | Timeout for each Apple data source |
| `--version`            |            | Print build information            |

## 📈 Metrics

Each scrape of `/metrics` reads `AssetCacheManagerUtil` and `Metrics.db` independently. If either fails, metrics from the other remain available.

| Metric                                       | Meaning                                                   |
| -------------------------------------------- | --------------------------------------------------------- |
| `assetcache_active`                          | Whether Apple reports Content Caching as active           |
| `assetcache_listen_port`                     | Reported TCP listening port, when present                 |
| `assetcache_tcp_connect_success`             | Whether an attempted local TCP connection succeeded       |
| `assetcache_cache_used_bytes`                | Logical bytes held in the cache                           |
| `assetcache_cache_limit_bytes`               | Configured cache limit                                    |
| `assetcache_cache_pressure_ratio`            | Maximum cache pressure during the last hour               |
| `assetcache_served_bytes_total{destination}` | Cumulative bytes returned to clients, children, and peers |
| `assetcache_stored_bytes_total{source}`      | Cumulative bytes stored from origin, parents, and peers   |
| `assetcache_interval_served_bytes{source}`   | Bytes served in the latest Apple metrics interval         |
| `assetcache_interval_requests{source}`       | Requests received in the latest interval                  |
| `assetcache_metrics_last_timestamp_seconds`  | Timestamp of the latest interval                          |
| `assetcache_status_up`                       | Whether `AssetCacheManagerUtil` was readable              |
| `assetcache_metrics_db_up`                   | Whether `Metrics.db` was readable and compatible          |
| `assetcache_scrape_success`                  | Whether both sources succeeded                            |

Apple can omit idle intervals from `Metrics.db`. Check `assetcache_metrics_db_up` before treating an old timestamp as a collection failure. The exporter opens `/Library/Application Support/Apple/AssetCache/Metrics/Metrics.db` read-only.

`assetcache_tcp_connect_success` is `0` if the connection failed and absent if the exporter skipped the check. The exporter tries the first reported address still assigned to the Mac, using the remaining status timeout. It skips the check if caching is inactive, there's no usable address or port, or the timeout has expired.

A successful connection confirms the local listener. Client reachability and content delivery need a separate check. The TCP result does not affect `assetcache_scrape_success`.

## 🧑‍💻 Development

`mise run build` produces a macOS arm64 binary at `./assetcache_exporter`. `mise run test` uses fixtures and runs without Content Caching enabled.
