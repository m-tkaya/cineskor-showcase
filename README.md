# CineSkor — Relational Database Engine & Movie/Series Analytics Platform

[![Live Site](https://img.shields.io/badge/Live%20Site-cineskor.com-e11d48?style=flat-square&logo=googlechrome&logoColor=white)](https://cineskor.com)
[![Status](https://img.shields.io/badge/Status-Closed--Source%20Showcase-334155?style=flat-square)](#closed-source-notice)

[🇬🇧 English](README.md) · [🇹🇷 Türkçe](README.tr.md)

> **🇹🇷 Türkçe Özet:** **CineSkor** ([cineskor.com](https://cineskor.com)), yaklaşık **1,06 milyon satırlık** BCNF normalize edilmiş **PostgreSQL 17** veritabanı üzerinde ORM kullanmadan parametreli ham SQL (`?`) ve `pyodbc`/`psqlODBC` bağlantı havuzuyla çalışan film ve dizi puanlama/analitik platformudur. Kapsamlı indeks ve sorgu planı optimizasyonlarıyla (`EXPLAIN ANALYZE` ile **287×** trigram arama, **97×** B-tree kadro erişimi ve **26×** `MATERIALIZED` CTE hızlanması) doğrulanmıştır. Detaylı Türkçe dokümantasyon için [README.tr.md](README.tr.md) dosyasına geçebilirsiniz.

---

## Overview

**CineSkor** is a full-stack movie and TV series rating aggregation and analytics platform live at **[cineskor.com](https://cineskor.com)**. It is engineered with a strict **database-first architecture** on a BCNF-normalized **PostgreSQL 17** schema (~**1.06 million rows**), communicating via **ORM-free parameterized raw SQL (`?`)** over `pyodbc`/`psqlODBC` connection pooling and explicit transaction management.

> This repository is a **public architecture & engineering showcase**. Production source code, ingestion jobs, and database credentials are kept private.

---

## Verified Database & Query Engineering Benchmarks

Benchmarks were recorded with `EXPLAIN ANALYZE` across **5 warm-cache runs** (median execution time, database-only latency excluding network RTT) on identical **~1.06M-row** datasets in both **local Docker PostgreSQL 17** and **Supabase PostgreSQL 17.11 (`eu-central-1`)**.

### 1. Indexing Strategy (`B-Tree`, Partial & `GIN pg_trgm`)

| Query / Workload | Index Applied | Local (No Index → Indexed) | Speedup | Supabase (No Index → Indexed) | Speedup |
|---|---|---:|---:|---:|---:|
| Title Cast Lookup (`P1`, ~130K rows) | `ix_oynar_icerik (icerik_id, sira)` | 6.78 ms → **0.07 ms** | **97×** | 3.84 ms → **0.12 ms** | **32×** |
| Person Credits (`P2`, ~330K guest rows) | `ix_ekip_kisi`, `ix_bolum_konuk_kisi`, `ix_bolum_ekip_kisi` | 24.73 ms → **1.94 ms** | **13×** | 19.47 ms → **1.87 ms** | **10×** |
| Person Awards (`P3`, partial index) | `ix_odul_kisi (kisi_id) WHERE kisi_id IS NOT NULL` | 3.69 ms → **0.04 ms** | **86×** | 4.02 ms → **0.12 ms** | **33×** |
| Name Substring Search (`P4`, `ILIKE '%...%'`) | `ix_kisi_ad_trgm USING gin (ad_soyad gin_trgm_ops)` | 68.03 ms → **0.40 ms** | **171×** | 178.07 ms → **0.62 ms** | **287×** |
| 5-Table Career Analytics (`S1`: `UNION`, `LATERAL`, `ROW_NUMBER`) | Composite / FK & partial indexes | 21.91 ms → **0.77 ms** | **28×** | 18.24 ms → **2.60 ms** | **7×** |
| Co-Star Recommendations (`S2`) | `ix_oynar_icerik` + `pk_oynar` | 8.63 ms → **2.61 ms** | **3.3×** | 8.39 ms → **4.58 ms** | **1.8×** |

*(Unindexed measurements drop candidate indexes inside a transaction and `ROLLBACK` immediately so the live schema is never altered.)*

### 2. Query-Plan Optimization (Full-Table Analytics)

For global analytical queries that aggregate entire tables (where indexes alone are not chosen by the planner), SQL query structure drove the latency reductions:

| Optimization | Before | After | Gain |
|---|---:|---:|---:|
| `MATERIALIZED` CTE for view score calculation (Top Directors) | 334 ms | **64 ms** | **5.2×** |
| `MATERIALIZED` CTE for view score calculation (Top Actors) | 4,734 ms | **179 ms** | **26.4×** |
| Window-function pre-filtering before `json_agg` (120K+ pairs → 3,812) | ~620 ms | **~315 ms** | **2.0×** |

---

## System Architecture

```mermaid
flowchart LR
    Client["Web Browser Client (HTML5, CSS3, Responsive Templates)"]
    App["Flask & Gunicorn Server (Modular Routes, Auth, Admin, Caching)"]
    DBPool["Raw-SQL Data Layer (pyodbc / psqlODBC Pool, Parameterized Queries, Explicit TX)"]
    PG["PostgreSQL 17 / Supabase (~1.06M Rows, BCNF Schema, Views, Materialized View, GIN/B-Tree)"]
    Tests["Verification Suite (13 Pytest Modules, SQL Constraint Tests, EXPLAIN ANALYZE Runner)"]

    Client -->|"HTTPS"| App
    App -->|"Domain Queries"| DBPool
    DBPool -->|"Parameterized SQL (?)"| PG
    Tests -.->|"CI / Local Validation"| App
    Tests -.->|"Constraints & Latency"| PG
```

---

## Relational Schema Overview (BCNF)

```mermaid
erDiagram
    ICERIK ||--o| FILM : "subtype"
    ICERIK ||--o| DIZI : "subtype"
    DIZI ||--o{ SEZON : "has"
    SEZON ||--o{ BOLUM : "has"
    DIZI ||--o{ DIZI_PLATFORM : ""
    PLATFORM ||--o{ DIZI_PLATFORM : ""
    ICERIK ||--o{ ICERIK_TUR : ""
    TUR ||--o{ ICERIK_TUR : ""
    KISI ||--o{ OYNAR : ""
    ICERIK ||--o{ OYNAR : ""
    KISI ||--o{ EKIP : ""
    ICERIK ||--o{ EKIP : ""
    BOLUM ||--o{ BOLUM_EKIP : ""
    KISI ||--o{ BOLUM_EKIP : ""
    BOLUM ||--o{ BOLUM_KONUK : ""
    KISI ||--o{ BOLUM_KONUK : ""
    ICERIK ||--o{ ODUL : ""
    KISI |o--o{ ODUL : ""
    ICERIK ||--o{ KAYNAK_PUANI : ""
    PUAN_KAYNAGI ||--o{ KAYNAK_PUANI : ""
    KULLANICI ||--o{ KULLANICI_PUANI : ""
    ICERIK ||--o{ KULLANICI_PUANI : ""
    KULLANICI ||--o{ IZLENEN : ""
    ICERIK ||--o{ IZLENEN : ""
    KULLANICI ||--o{ IZLEME_LISTESI : ""
    ICERIK ||--o{ IZLEME_LISTESI : ""
    KULLANICI ||--o{ YORUM : ""
    ICERIK ||--o{ YORUM : ""
    ICERIK |o--o{ HABER : ""
    KISI |o--o{ HABER : ""
```

---

## Key Engineering Highlights

- **Strict Raw-SQL Architecture (Zero ORM):** Every read, write, filter, and analytical aggregation executes through parameterized (`?`) SQL statements with explicit connection pooling and transaction boundaries.
- **Role-Based Access & Integrity Constraints:** Supertype/subtype inheritance (`icerik` → `film` / `dizi`), `CHECK` constraints, partial unique indexes, composite keys, and dedicated SQL role definitions.
- **Automated Testing & Verification:** **13 Pytest test suites** covering routes, auth, roles, views, caching, search, admin, and database helpers, plus a dedicated **SQL constraint test suite** (`kisit_testleri.sql`) and reproducible `EXPLAIN ANALYZE` benchmarking tooling (`olc.py`).
- **Containerized Production Deployment:** Dockerized Gunicorn runtime deployed on **Railway** backed by managed **Supabase PostgreSQL 17**, with automated maintenance workflows.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Backend** | Python 3.12, Flask, Gunicorn, `pyodbc`, `psqlODBC` |
| **Database** | PostgreSQL 17 (Supabase), PL/pgSQL, `pg_trgm` (GIN Trigram), B-Tree & Partial Indexes, Materialized Views |
| **Frontend** | HTML5, CSS3, JavaScript (Server-Rendered Templates) |
| **Testing & Quality** | Pytest (13 modules), SQL Constraint Tests, `EXPLAIN ANALYZE` Benchmark Runner |
| **Infrastructure** | Docker, Railway, Supabase, GitHub Actions |

---

## Screenshots & Live Preview

- **Live Web Platform:** [https://cineskor.com](https://cineskor.com)
- **Technical Walkthrough:** Full schema scripts, query plans, ER/EER diagrams, and backend code walkthroughs are available during technical interviews.

---

## Closed-Source Notice

> **Note:** Application source code, data ingestion jobs, and production database credentials are kept private for security and operational reasons. A **live demonstration and full code walkthrough** are available during technical interviews.
