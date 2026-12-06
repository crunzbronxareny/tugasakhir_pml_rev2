# Dataset Publik Penelitian NAGAE (Indonesia 514 Kab/Kota, US Counties, Eurostat NUTS-2 & Subnational ASEAN-207)

Folder ini berisi seluruh dataset siap pakai (0 `NaN`, 0 duplikat kunci, 0 simpul graf terisolasi) untuk keperluan riset publik dan replikasi model Spasial maupun Spatio-Temporal.

## Daftar File Dataset

| File | Cakupan | Baris | Keterangan |
|---|---|---:|---|
| `01_indonesia_514_kabkota_2025_multidomain.csv` | Indonesia 514 Kab/Kota (2025) | 514 | 40 kolom: TPT 2025, APBD DJPK `p=12`, PDRB, Pendidikan (`rls`, `hls`), Kesehatan (`uhh`), Kemiskinan (`p0_miskin`), Infrastruktur (`air_layak`, `sanitasi_layak`, `listrik_pct`), **Jumlah Penduduk & Usia Produktif**, **Penduduk 15+ Bekerja (Sakernas)**, & **Indeks Kemahalan Konstruksi (`ikk_konstruksi`)**. |
| `02_indonesia_514_kabkota_2022_2025_panel.csv` | Indonesia 514 Kab/Kota (2022–2025) | 2,056 | 38 kolom panel tahunan seimbang (`514 x 4 tahun`). |
| `03_indonesia_514_graf_hibrida_1070_sisi.csv` | Graf Indonesia 514 | 1,070 | 991 batas darat + 79 penyeberangan laut ASDP/PELNI/Suramadu (`0` pulau terisolasi). |
| `04_p1_us_counties_2024_spatial.csv` | Amerika Serikat (2024) | 3,130 | US Census SAIPE 2024 + Population Estimates. |
| `05_p1_us_counties_2021_2024_panel.csv` | Amerika Serikat (2021–2024) | 12,520 | Panel tahunan seimbang (`3,130 x 4 tahun`). |
| `06_p1_us_counties_edges_9096.csv` | Graf US Counties | 9,096 | Queen contiguity + sea bridges (`0` isolated). |
| `07_p2_eurostat_nuts2_2024_2025_spatial.csv` | Eropa NUTS-2 (2024–2025) | 253 | Eurostat REST + GISCO. |
| `08_p2_eurostat_nuts2_2022_2025_panel.csv` | Eropa NUTS-2 (2022–2025) | 1,012 | Panel tahunan seimbang (`253 x 4 tahun`). |
| `09_p2_eurostat_nuts2_edges_563.csv` | Graf Eurostat NUTS-2 | 563 | Land + maritime bridges (`0` isolated). |
| `10_p3_asean_subnational_207_2018_spatial.csv` | Asia Tenggara Subnational (2018) | 207 | DOSE v2.11 (`IDN 32, MYS 15, THA 77, PHL 17, VNM 63`) + World Bank WDI (`SGP, BRN, TLS = 1 unit`). |
| `11_p3_asean_subnational_207_2014_2018_panel.csv` | Asia Tenggara Subnational (2014–2018) | 1,035 | Panel tahunan seimbang (`207 x 5 tahun`). |
| `12_p3_asean_subnational_207_edges_412.csv` | Graf ASEAN-207 | 412 | Hybrid Land+Maritime (`0` isolated, `1` komponen). |
| `13_p3_asean_subnational_207.geojson` | Batas Poligon ASEAN-207 | 207 | GADM 4.1 dissolved boundaries. |
