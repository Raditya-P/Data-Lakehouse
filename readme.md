# Scalable and ACID-Compliant Data Lakehouse

Undergraduate Thesis (S1 Teknologi Informasi, Institut Teknologi Sepuluh Nopember) — **Raditya Pratama**.

## Overview

This repository contains the containerized **Data Lakehouse** stack built with **Apache Iceberg**, **Trino 410**, **MinIO (S3-compatible object storage)**, **Apache Hive Metastore**, **MariaDB**, and **Metabase**, paired with real-time infrastructure observability via **Prometheus**, **Grafana**, and **cAdvisor**.

The cluster was evaluated across synthetic cyberattack event datasets scaling from **100 MB to 10 GB** (21.68 million rows in the 5 GB table) across two Ubuntu VMs:
- **84.8% faster analytical queries** compared to a standalone PostgreSQL baseline.
- **+19.8% additional speedup** through horizontal scaling.
- **50/50 ACID integrity tests passed** per aspect (Atomicity, Consistency, Isolation, Durability).
- Real-time container CPU, memory, and disk telemetry captured via Prometheus/Grafana to identify worker memory exhaustion limits on 8 GB RAM nodes.

## Architecture

![Scalable and ACID-Compliant Data Lakehouse Architecture](docs/architecture.png)

*(Vector source available at [`docs/architecture.svg`](docs/architecture.svg).)*

| Layer / Service | Image | Loopback Port | Role |
|---|---|---|---|
| **Trino** | `trinodb/trino:410` | `127.0.0.1:8080` | MPP SQL query engine (Coordinator + Worker scale-out) |
| **Hive Metastore** | `bitsondatadev/hive-metastore:3.0.0` | `127.0.0.1:9083` | Iceberg & Hive table catalog (Thrift) |
| **MariaDB** | `mariadb:10.11.2` | `127.0.0.1:3306` | `metastore_db` relational backend |
| **MinIO** | `minio/minio:RELEASE.2023-03-24T21-41-23Z` | `127.0.0.1:9000` / `:9001` | S3-compatible object storage (Iceberg Parquet/ORC files) |
| **trino-setup** | Local build (`./cli`) | — | One-shot CLI setup for SQL DDL & staging |
| **Metabase** | `metabase/metabase:v0.50.32` | `127.0.0.1:3000` | BI dashboards querying Trino via JDBC/HTTP |
| **cAdvisor** | `gcr.io/cadvisor/cadvisor:v0.49.1` | `127.0.0.1:8081` | Container CPU, memory, and disk I/O telemetry |
| **Prometheus** | `prom/prometheus:v2.54.1` | `127.0.0.1:9090` | Metrics scraping & time-series storage |
| **Grafana** | `grafana/grafana:11.2.2` | `127.0.0.1:3001` | Live telemetry dashboards |

## Local Setup

1. Copy `.env.example` to `.env` and set strong local credentials:
   ```bash
   cp .env.example .env
   ```
2. Render `metastore_conf/metastore-site.xml` with your local `.env` values (or substitute `${MYSQL_USER}`, `${MYSQL_PASSWORD}`, `${MINIO_ROOT_USER}`, and `${MINIO_ROOT_PASSWORD}` locally before starting).
3. Start the stack (all ports are bound to `127.0.0.1` only):
   ```bash
   docker compose up -d
   ```

## Security Hardening Notes

This repository was originally created as a controlled academic benchmark environment and subsequently hardened for public reference:
- All hardcoded laboratory credentials were removed from tracked configuration files and migrated to `.env` / `${ENV:...}` substitution (historical commits only ever contained local throwaway Docker credentials).
- Local Metabase H2 database binaries (`*.mv.db`, `*.trace.db`) were removed and gitignored.
- Container ports are restricted to `127.0.0.1` loopback interfaces, image versions are pinned, and Metabase was updated beyond `v0.46.6.1` to remediate `CVE-2023-38646`.
- For any production deployment, enable TLS on MinIO/Trino/MariaDB endpoints, enforce encryption at rest, and configure RBAC/ABAC access policies.
