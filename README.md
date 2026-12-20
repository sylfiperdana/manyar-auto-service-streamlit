# Manyar Auto Service — Business Intelligence Dashboard

Dashboard Streamlit untuk memantau KPI servis, biaya sparepart, dan inventori bengkel pada studi kasus CV. Manyar Auto Service.

> **Catatan data:** Dataset proyek digunakan untuk pemantauan KPI servis, biaya, dan inventori bengkel CV. Manyar Auto Service. Kolom pribadi pelanggan (nama, telepon, nomor polisi) tidak dibawa ke dashboard.

## Isi folder

```text
manyar-auto-service-dashboard-main/
├── app.py
├── requirements.txt
├── README.md
├── run_dashboard.bat
├── logo.png
└── data/
    ├── dashboard_service.csv
    ├── dashboard_inventory.csv
    ├── dashboard_usage.csv
    ├── dashboard_kpi_target.csv         (opsional)
    └── dashboard_kpi_durasi_band.csv    (opsional)
```

## 1. Siapkan data

Dashboard membaca lima file data yang sudah bersih di folder `data/`:

| File | Isi |
|---|---|
| `dashboard_service.csv` | Satu baris per servis: tanggal, kategori, tingkat keparahan, status ACC, durasi, estimasi, dan biaya sparepart |
| `dashboard_usage.csv` | Penggunaan sparepart per servis |
| `dashboard_inventory.csv` | Snapshot stok sparepart akhir periode |
| `dashboard_kpi_target.csv` | Baseline dan target KPI (opsional) |
| `dashboard_kpi_durasi_band.csv` | Rentang normal durasi per kategori (opsional) |

Letakkan kelima file tersebut di folder `data/`. Apabila dua file opsional tidak tersedia, dashboard tetap berjalan tanpa pembanding KPI dan tabel rentang normal durasi.

## 2. Jalankan di Windows

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

Cara alternatif: klik dua kali `run_dashboard.bat`.

Setelah berhasil, Streamlit akan membuka dashboard di browser. Jika tidak terbuka otomatis, akses alamat lokal yang ditampilkan di terminal, biasanya:

`http://localhost:8501`

> Bila data diganti saat aplikasi sedang berjalan, hentikan aplikasi (Ctrl+C), jalankan ulang, lalu muat ulang halaman, karena Streamlit menyimpan hasil baca CSV di cache.

## 3. Jalankan di macOS/Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

## 4. Fitur dashboard

Dashboard terdiri atas tiga halaman (tab): **Ringkasan & Insight**, **Analisis Operasional**, dan **Inventori & Keputusan**.

### Filter global
- Rentang tanggal servis.
- Kategori pekerjaan/kerusakan.
- Tingkat keparahan.

Filter diterapkan pada KPI operasional, tren servis, biaya sparepart, dan analisis penggunaan sparepart.

### Enam KPI
1. Total servis.
2. ACC rate.
3. Rata-rata durasi servis ACC.
4. Selisih estimasi waktu (MAPE).
5. Jumlah item stok kritis.
6. Total biaya sparepart.

KPI inventori merupakan snapshot akhir periode sehingga tidak berubah mengikuti filter tanggal servis.

### Visualisasi dan insight
- Tren jumlah servis per bulan (grafik garis).
- Komposisi persetujuan servis.
- Rata-rata durasi per kategori pekerjaan/kerusakan.
- Rata-rata durasi per tingkat keparahan.
- Selisih estimasi waktu per kategori kerusakan.
- Tren biaya sparepart per bulan (grafik garis; sumbu Y tidak dimulai dari nol).
- Sepuluh sparepart dengan penggunaan tertinggi.
- Tabel inventori kritis dan kesenjangan stok terhadap minimum.
- Insight numerik dan rekomendasi tindakan.

## 5. Catatan metodologis

- ACC rate dihitung dari seluruh servis yang lolos filter.
- Durasi rata-rata dan selisih estimasi (MAPE) dihitung hanya dari servis ACC dengan durasi aktual valid.
- MAPE adalah rata-rata persentase kesalahan absolut antara estimasi dan durasi aktual, dengan durasi aktual lebih besar dari nol. Nilainya dibaca sebagai "rata-rata estimasi meleset sekian persen dari waktu pengerjaan sebenarnya".
- Selisih estimasi pada dashboard dihitung dari kolom estimasi pada dataset, **bukan** dari model estimasi tim. Setelah model dipakai pada transaksi riil, KPI ini dipakai untuk memantau akurasinya. Target MAPE < 10% adalah target uji, bukan klaim capaian.
- Total biaya sparepart dihitung dari kolom `biaya_sparepart` per servis (hanya biaya sparepart, tidak termasuk jasa).
- Item stok kritis didefinisikan sebagai `stok_akhir <= stok_minimum`.
- Data inventori merupakan snapshot akhir periode sehingga tidak berubah oleh filter tanggal.
- Tabel penggunaan sparepart mengikuti servis yang lolos seluruh filter.
- Label angka pada grafik biaya per bulan hanya ditampilkan bila periode tidak lebih dari 12 bulan.
- Proporsi stok kritis bukan probabilitas stock-out di masa depan.

## 6. Deploy ke Streamlit Community Cloud

1. Pastikan `app.py`, `requirements.txt`, dan folder `data/` (lima CSV) ada di repository GitHub.
2. Pastikan data yang diunggah telah disanitasi dan diizinkan untuk dibagikan (tanpa nama, telepon, atau nomor polisi pelanggan).
3. Buka Streamlit Community Cloud, pilih **New app**, lalu pilih repository, branch, dan file utama `app.py` (untuk repository tim, jalur file utamanya `DS/manyar-auto-service-dashboard-main/app.py`).
4. Deploy dan uji semua filter, tab, dan tabel.
5. Aplikasi yang sudah ter-deploy akan diperbarui otomatis setiap ada perubahan pada branch yang dipakai.

## Tautan dashboard
https://manyar-auto-service-app-ugzcjxydmzuxesbbwitahy.streamlit.app/