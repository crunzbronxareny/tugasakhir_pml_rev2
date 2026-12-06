# Modified Two-Stage Spatial & Spatio-Temporal NAGAE — Indonesia & Subnational ASEAN-207

Official two-track research repository (**pure Spatial `<= 2025`** separated cleanly from **Spatio-Temporal multi-year panel effects**), authored by **Jhonathan Putro Siahaan (2606845806)**, Faculty of Computer Science, Universitas Indonesia.

## 1. Repository Structure (Two Completely Separated Tracks)

```text
├── 01_Spatial_Wilayah_2025/          # Pure Spatial Cross-Sectional (Latest Year <= 2025)
│   ├── data_dan_metadata/            # Indonesia 2025 (514), US Counties 2024 (3,130), Eurostat 2025 (253), ASEAN Subnational 2018 (207 units) + Metadata
│   ├── figures/                      # 6 Publication-Grade English 300-DPI PNG + 6 Editable Vector SVG
│   ├── notebook/                     # Colab_Kaggle_01_Spatial_NAGAE_2025.ipynb (Google Drive 'PML Tugas Akhir' auto-resume)
│   ├── website/                      # Website_01_Spatial_Simulasi_XAI_Metadata_2025.html (OpenStreetMap + Offline GeoJSON + Three.js)
│   ├── presentasi/                   # Presentasi_01_Spatial_NAGAE_2025_Jhonathan_2606845806.pptx
│   └── laporan/                      # Laporan_01_Spatial_NAGAE_2025_Jhonathan_2606845806 (.docx & .pdf)
│
├── 02_SpatioTemporal_Efek_Waktu/     # Pure Spatio-Temporal Causal Panels (Out-of-Time Evaluation)
│   ├── data_dan_metadata/            # Indo 2022–25 (2,056), US 2021–24 (12,520), EU 2022–25 (1,012), ASEAN-207 2014–18 (1,035) + Metadata
│   ├── figures/                      # 4 English 300-DPI PNG + 4 Editable Vector SVG
│   ├── notebook/                     # Colab_Kaggle_02_SpatioTemporal_NAGAE_Panel.ipynb (Google Drive 'PML Tugas Akhir' auto-resume)
│   ├── website/                      # Website_02_SpatioTemporal_Simulasi_XAI_Metadata.html (Wave 1 -> Wave 2 OpenOSM + 3D Simulator)
│   ├── presentasi/                   # Presentasi_02_SpatioTemporal_NAGAE_Jhonathan_2606845806.pptx
│   └── laporan/                      # Laporan_02_SpatioTemporal_NAGAE_Jhonathan_2606845806 (.docx & .pdf)
│
├── dataset_publik/                   # Unified public dataset folder (all CSVs, graphs, GeoJSON, & README_DATASET.md)
├── data_tpt/                         # Indonesia raw tables & hybrid edge list
└── Verifikasi_Seluruh_Dataset_2025.md
```

**Repository URL:** `https://github.com/crunzbronxareny/tugasakhir_pml_rev2.git`

## 2. Synchronized Dataset Portfolio (Zero Isolated Nodes, 12/12 Forensic Checks PASS)

| Role | Region & Granularity | Track 1 Spatial Year | Track 2 Panel Window | Nodes / Unit | Unique Edges (0 Isolated) |
|---|---|---:|---:|---:|---:|
| **Main** | Indonesia Regencies/Cities (`idkab`) | 2025 (`514` rows) | 2022–2025 (`2,056` rows) | `514` | `1,070` (991 Land + 79 ASDP/PELNI) |
| **P1** | US Counties (`FIPS`, Census SAIPE+Pop) | 2024 (`3,130` rows) | 2021–2024 (`12,520` rows) | `3,130` | `9,096` (Queen + Sea Bridges) |
| **P2** | Europe Eurostat (`NUTS-2`) | 2024–2025 (`253` rows) | 2022–2025 (`1,012` rows) | `253` | `563` (Land + Maritime) |
| **P3** | ASEAN Subnational (DOSE v2.11 + WDI; **SGP/BRN/TLS = 1 unit each**) | 2018 (`207` rows) | 2014–2018 (`1,035` rows) | `207` | `412` (Land + Maritime, 1 component) |

## 3. Live Executed Headline Benchmarks

- **Spatial Track (`<= 2025` Cross-Sectional, 5-Fold OOF):**
  - **Indonesia 2025 (`N=514, p=25`):** `NAGAE + Hybrid Dual-Path` OOF R2 = **0.5893** (vs LightGBM `0.5420`, FT-Transformer `0.5380`, PyG GATv2 E2E `0.3832`).
  - **US Counties 2024 (`N=3,130`):** `NAGAE + Hybrid Dual-Path` OOF R2 = **0.8504**, ROC-AUC = **0.9481**.
  - **Eurostat NUTS-2 2024–2025 (`N=253`):** `NAGAE + Hybrid Dual-Path` OOF R2 = **0.6878**, ROC-AUC = **0.9526**.
  - **ASEAN Subnational 2018 (`N=207`):** `NAGAE + Hybrid Dual-Path` OOF R2 = **0.7688**, ROC-AUC = **0.8992**.
- **Spatio-Temporal Track (Chronological Out-of-Time 1-Yr Lag):**
  - **Indonesia `2022–24 -> 2025`:** `ST-NAGAE + LightGBM` OOT R2 = **0.8779** (`ST-NAGAE + Hybrid` `0.8763`).
  - **US Counties `2021–23 -> 2024`:** `ST-NAGAE + Hybrid Dual-Path` OOT R2 = **0.9263**.
  - **Eurostat `2022–24 -> 2025`:** `ST-NAGAE + Hybrid Dual-Path` OOT R2 = **0.9139**.
  - **ASEAN-207 `2014–17 -> 2018`:** `ST-NAGAE + Hybrid Dual-Path` OOT R2 = **0.9604**.

## 4. Google Colab & Kaggle Execution
Open either `01_Spatial_Wilayah_2025/notebook/Colab_Kaggle_01_Spatial_NAGAE_2025.ipynb` or `02_SpatioTemporal_Efek_Waktu/notebook/Colab_Kaggle_02_SpatioTemporal_NAGAE_Panel.ipynb`:
- Automatically mounts Google Drive and creates `/content/drive/MyDrive/PML Tugas Akhir/`.
- Atomic `CheckpointManager` saves every completed benchmark step and resumes seamlessly if interrupted.
