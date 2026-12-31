# CineSkor — İlişkisel Veritabanı Motoru ve Film/Dizi Analitik Platformu

[![Live Site](https://img.shields.io/badge/Canl%C4%B1%20Site-cineskor.com-e11d48?style=flat-square&logo=googlechrome&logoColor=white)](https://cineskor.com)
[![Status](https://img.shields.io/badge/Durum-Kapal%C4%B1%20Kaynak%20Vitrin-334155?style=flat-square)](#kapali-kaynak-bildirimi)

[🇬🇧 English](README.md) · [🇹🇷 Türkçe](README.tr.md)

> **🇬🇧 English Summary:** **CineSkor** ([cineskor.com](https://cineskor.com)) is a movie and TV series rating aggregation & analytics platform running on a BCNF-normalized **~1.06M-row PostgreSQL 17** database via **ORM-free parameterized raw SQL (`?`)** and `pyodbc`/`psqlODBC` connection pooling. Verified with `EXPLAIN ANALYZE` benchmarks showing up to **287×** trigram search, **97×** B-tree cast lookup, and **26×** `MATERIALIZED` CTE speedups. Switch to [README.md](README.md) for the English version.

---

## Genel Bakış

**CineSkor**, **[cineskor.com](https://cineskor.com)** adresinde yayında olan tam yığın (full-stack) film ve dizi puanlama/analitik platformudur. BCNF normal formuna göre tasarlanmış yaklaşık **1,06 milyon satırlık PostgreSQL 17** şeması üzerinde **ORM kullanmadan parametreli ham SQL (`?`)**, `pyodbc`/`psqlODBC` bağlantı havuzu ve açık transaction yönetimiyle çalışır.

> Bu depo **herkese açık mimari ve mühendislik vitrinidir**. Üretim kaynak kodu, veri güncelleme işleri ve veritabanı kimlik bilgileri güvenlik gerekçesiyle gizli tutulmaktadır.

---

## Doğrulanmış Veritabanı ve Sorgu Performansı Ölçümleri

Ölçümler aynı **~1,06 milyon satırlık** veri seti üzerinde **yerel Docker PostgreSQL 17** ve **Supabase PostgreSQL 17.11 (`eu-central-1`)** ortamlarında `EXPLAIN ANALYZE` ile (ısınma turu sonrası **5 koşumun ortancası**, yalnızca veritabanı yürütme süresi) alınmıştır.

### 1. İndeksleme Stratejisi (`B-Tree`, Kısmi İndeks ve `GIN pg_trgm`)

| Sorgu / İş Yükü | Eklenen İndeks | Yerel (İndekssiz → İndeksli) | Hızlanma | Supabase (İndekssiz → İndeksli) | Hızlanma |
|---|---|---:|---:|---:|---:|
| İçerik Kadro Sorgusu (`P1`, ~130 bin satır) | `ix_oynar_icerik (icerik_id, sira)` | 6,78 ms → **0,07 ms** | **97×** | 3,84 ms → **0,12 ms** | **32×** |
| Kişi Görevleri (`P2`, ~330 bin konuk satırı) | `ix_ekip_kisi`, `ix_bolum_konuk_kisi`, `ix_bolum_ekip_kisi` | 24,73 ms → **1,94 ms** | **13×** | 19,47 ms → **1,87 ms** | **10×** |
| Kişi Ödülleri (`P3`, kısmi indeks) | `ix_odul_kisi (kisi_id) WHERE kisi_id IS NOT NULL` | 3,69 ms → **0,04 ms** | **86×** | 4,02 ms → **0,12 ms** | **33×** |
| Ada Göre Arama (`P4`, `ILIKE '%...%'`) | `ix_kisi_ad_trgm USING gin (ad_soyad gin_trgm_ops)` | 68,03 ms → **0,40 ms** | **171×** | 178,07 ms → **0,62 ms** | **287×** |
| 5 Tablolu Kariyer Analizi (`S1`: `UNION`, `LATERAL`, `ROW_NUMBER`) | Bileşik / FK ve kısmi indeksler | 21,91 ms → **0,77 ms** | **28×** | 18,24 ms → **2,60 ms** | **7×** |
| Benzer Yapımlar (`S2`) | `ix_oynar_icerik` + `pk_oynar` | 8,63 ms → **2,61 ms** | **3,3×** | 8,39 ms → **4,58 ms** | **1,8×** |

*(İndekssiz ölçümlerde ilgili indeksler transaction içinde düşürülüp sonunda `ROLLBACK` edilerek şema bozulmadan test edilmiştir.)*

### 2. Sorgu Planı Optimizasyonu (Tüm Tabloyu Özetleyen Analitikler)

Tüm tabloyu tarayan özet sorgularda indeks tek başına yeterli olmadığından sorgu yapısı yeniden kurgulandı:

| Optimizasyon | Önce | Sonra | Kazanç |
|---|---:|---:|---:|
| Bileşik puan CTE'sinin `MATERIALIZED` edilmesi (Efsane Yönetmenler) | 334 ms | **64 ms** | **5,2×** |
| Bileşik puan CTE'sinin `MATERIALIZED` edilmesi (Efsane Oyuncular) | 4.734 ms | **179 ms** | **26,4×** |
| `json_agg` öncesi pencere fonksiyonuyla erken eleme (120K+ çift → 3.812) | ~620 ms | **~315 ms** | **2,0×** |

---

## Sistem Mimarisi

```mermaid
flowchart LR
    Client["Web Tarayıcı İstemcisi (HTML5, CSS3, Duyarlı Şablonlar)"]
    App["Flask & Gunicorn Sunucusu (Modüler Rotalar, Yetkilendirme, Admin, Önbellek)"]
    DBPool["Ham SQL Veri Katmanı (pyodbc / psqlODBC Havuzu, Parametreli Sorgular, Açık TX)"]
    PG["PostgreSQL 17 / Supabase (~1,06M Satır, BCNF Şema, View, Materialized View, GIN/B-Tree)"]
    Tests["Doğrulama Paketi (13 Pytest Modülü, SQL Kısıt Testleri, EXPLAIN ANALYZE Aracı)"]

    Client -->|"HTTPS"| App
    App -->|"Alan Sorguları"| DBPool
    DBPool -->|"Parametreli SQL (?)"| PG
    Tests -.->|"CI / Yerel Doğrulama"| App
    Tests -.->|"Kısıt & Performans"| PG
```

---

## İlişkisel Şema Özeti (BCNF)

```mermaid
erDiagram
    ICERIK ||--o| FILM : "alt sınıf"
    ICERIK ||--o| DIZI : "alt sınıf"
    DIZI ||--o{ SEZON : "içerir"
    SEZON ||--o{ BOLUM : "içerir"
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

## Öne Çıkan Mühendislik Noktaları

- **ORM'siz Ham SQL Mimarisi:** Tüm okuma, yazma, arama ve analitik sorgular parametreli (`?`) SQL ifadeleriyle, bağlantı havuzu ve açık transaction sınırlarıyla çalışır.
- **Kısıtlar ve Rol Tabanlı Güvenlik:** Üst/alt sınıf kalıtımı (`icerik` → `film` / `dizi`), `CHECK` kısıtları, kısmi tekil indeksler, bileşik anahtarlar ve PostgreSQL rol tanımları.
- **Otomatik Test ve Doğrulama:** Rotalar, oturum/rol yetkilendirmesi, view'lar, önbellek, arama ve veritabanı yardımcıları için **13 Pytest modülü**, ayrı **SQL kısıt testi paketi** (`kisit_testleri.sql`) ve tekrarlanabilir `EXPLAIN ANALYZE` ölçüm aracı (`olc.py`).
- **Konteynerize Dağıtım:** **Docker** + Gunicorn ile **Railway** üzerinde, yönetilen **Supabase PostgreSQL 17** altyapısıyla yayında.

---

## Teknoloji Yığını

| Katman | Teknolojiler |
|---|---|
| **Backend** | Python 3.12, Flask, Gunicorn, `pyodbc`, `psqlODBC` |
| **Veritabanı** | PostgreSQL 17 (Supabase), PL/pgSQL, `pg_trgm` (GIN Trigram), B-Tree ve Kısmi İndeksler, Materialized View |
| **Frontend** | HTML5, CSS3, JavaScript (Sunucu Taraflı Şablonlar) |
| **Test ve Kalite** | Pytest (13 modül), SQL Kısıt Testleri, `EXPLAIN ANALYZE` Ölçüm Aracı |
| **Altyapı** | Docker, Railway, Supabase, GitHub Actions |

---

## Canlı Önizleme

- **Canlı Web Platformu:** [https://cineskor.com](https://cineskor.com)
- **Teknik İnceleme:** Şema betikleri, sorgu planları, ER/EER diyagramları ve arka uç kodu teknik mülakatlar sırasında canlı olarak incelenebilir.

---

## Kapalı Kaynak Bildirimi

> **Not:** Uygulama kaynak kodu, veri güncelleme işleri ve üretim veritabanı kimlik bilgileri güvenlik ve operasyonel gerekçelerle gizlidir. Teknik mülakatlar sırasında **canlı gösterim ve kapsamlı kod incelemesi** sağlanabilir.
