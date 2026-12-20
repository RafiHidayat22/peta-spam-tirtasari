# Peta Zonasi dan Prioritas Distribusi Air Bersih – SPAM Tirtasari

Interface peta interaktif hasil Tugas Akhir *Zonasi Distribusi Air Bersih Menggunakan K-Means dan Weighted Linear Combination (Studi Kasus: SPAM Tirtasari)*, Rafi Hidayatulloh, Telkom University Purwokerto (2026).

## Isi
- `index.html` – interface peta: zonasi K-Means, indeks prioritas WLC berbobot EWM, rumah prioritas Tinggi, dan rekomendasi penempatan infrastruktur (periode 2021–2024 dan 2025).
- `data/` – file Excel hasil penelitian yang dibaca langsung oleh peta:
  - `Profil_Cluster_Kategorisasi_SPAM_2025.xlsx`, `Profil_Cluster_Kategorisasi_SPAM_2021_2024.xlsx` (sheet `Profil_Rumah`)
  - `Hasil_EWM_WLC_SPAM_2025_Maksimal.xlsx`, `Hasil_EWM_WLC_SPAM_2021_2024_Maksimal.xlsx` (sheet `WLC_Cluster2`, `EWM_Bobot`, `Info_Skenario`)

## Privasi
Kolom **Nama** pelanggan sudah dihapus dari semua file Excel di repositori ini. Rumah hanya ditandai dengan kode R1–R100. Kolom dan angka lainnya sama dengan file hasil penelitian.


Peta dasar memakai Esri dan OpenStreetMap; pustaka: Leaflet dan SheetJS.
