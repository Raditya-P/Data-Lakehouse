# Scalable and ACID-Compliant Data Lakehouse

Undergraduate Thesis (S1 Teknologi Informasi, Institut Teknologi Sepuluh Nopember) — **Raditya Pratama**.

## Overview

This repository contains the containerized **Data Lakehouse** stack built with **Apache Iceberg**, **Trino 410**, **MinIO (S3-compatible object storage)**, **Apache Hive Metastore**, **MariaDB**, and **Metabase**, paired with real-time infrastructure observability via **Prometheus**, **Grafana**, and **cAdvisor**.

The cluster was evaluated across synthetic cyberattack event datasets scaling from **100 MB to 10 GB** (21.68 million rows in the 5 GB table) across two Ubuntu VMs:
- **84.8% faster analytical queries** compared to a standalone PostgreSQL baseline.
- **+19.8% additional speedup** through horizontal scaling.
- **50/50 ACID integrity tests passed** per aspect (Atomicity, Consistency, Isolation, Durability).
- Real-time container CPU, memory, and disk telemetry captured via Prometheus/Grafana to identify worker memory exhaustion limits on 8 GB RAM nodes.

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
