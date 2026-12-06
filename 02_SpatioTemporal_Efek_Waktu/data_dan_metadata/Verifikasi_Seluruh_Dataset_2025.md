# Laporan Verifikasi Forensik Seluruh Dataset & Graf (2025 Update)

Seluruh dataset telah diaudit dari file mentah hingga siap model: **0 duplikat kunci, 0 nilai NaN/Inf, 0 self-loop, dan 0 simpul terisolasi**. Data **Beijing AQI** telah dihapus dan digantikan oleh **Subnational ASEAN (207 Unit ADM1/ADM0)**.

| Track | Dataset | Baris | Kolom | Duplikat | NaN | Inf | Mean Target | Status |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `01_Spatial` | **Indo_2025_Multidomain** | 514 | 35 | 0 | 0 | 0 | 4.2417 | **PASS** |
| `01_Spatial` | **P1_US_Counties_2024** | 3130 | 18 | 0 | 0 | 0 | 14.1097 | **PASS** |
| `01_Spatial` | **P2_Eurostat_2024_2025** | 253 | 12 | 0 | 0 | 0 | 6.1881 | **PASS** |
| `01_Spatial` | **P3_ASEAN_Subnational_2018** | 207 | 22 | 0 | 0 | 0 | 8.1032 | **PASS** |
| `02_SpatioTemporal` | **Indo_Panel_2022_2025** | 2056 | 33 | 0 | 0 | 0 | 4.3783 | **PASS** |
| `02_SpatioTemporal` | **P1_US_Panel_2021_2024** | 12520 | 14 | 0 | 0 | 0 | 14.4615 | **PASS** |
| `02_SpatioTemporal` | **P2_Eurostat_Panel_2022_2025** | 1012 | 12 | 0 | 0 | 0 | 6.3816 | **PASS** |
| `02_SpatioTemporal` | **P3_ASEAN_Subnat_Panel_2014_2018** | 1035 | 22 | 0 | 0 | 0 | 8.021 | **PASS** |

## Verifikasi Topologi Graf Spasial (0 Simpul Putus)

| Graf Spasial | Simpul Terhubung | Sisi Unik | Self-Loop | Isolasi | Komponen | Derajat `[Min..Mean..Max]` | Status |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Indonesia_514_Hybrid** | 514/514 | 1070 | 0 | 0 | 4 | `[1 .. 4.16 .. 11]` | **PASS** |
| **US_Counties_3130_Hybrid** | 3130/3130 | 9096 | 0 | 0 | 4 | `[1 .. 5.81 .. 14]` | **PASS** |
| **Eurostat_253_Hybrid** | 253/253 | 563 | 0 | 0 | 4 | `[1 .. 4.45 .. 10]` | **PASS** |
| **ASEAN_Subnational_207_Hybrid** | 207/207 | 412 | 0 | 0 | 1 | `[1 .. 3.98 .. 9]` | **PASS** |