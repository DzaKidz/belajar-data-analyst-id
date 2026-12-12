# Dataset

Setiap dataset di folder ini wajib dicatat di sini: sumbernya, kapan diambil, dan apa yang diubah.

## penduduk_provinsi_2024.csv

Data penduduk 38 provinsi di Indonesia tahun 2024.

- **Sumber:** Badan Pusat Statistik (BPS), tabel *Penduduk, Laju Pertumbuhan Penduduk, Distribusi Persentase Penduduk, Kepadatan Penduduk, Rasio Jenis Kelamin Penduduk Menurut Provinsi, 2024*
- **Tautan:** https://www.bps.go.id/id/statistics-table/3/V1ZSbFRUY3lTbFpEYTNsVWNGcDZjek53YkhsNFFUMDkjMyMwMDAw/jumlah-penduduk--laju-pertumbuhan-penduduk--distribusi-persentase-penduduk--kepadatan-penduduk--rasio-jenis-kelamin-penduduk-menurut-provinsi.html?year=2024
- **Diambil:** Desember 2026

**Perubahan dari data asli:**
- Nama kolom diubah menjadi huruf kecil tanpa spasi
- Format angka Indonesia (`5.554,8`) diubah ke format standar (`5554.8`)
- Baris total "Indonesia" dihapus

| Kolom | Arti | Satuan |
|---|---|---|
| `provinsi` | Nama provinsi | - |
| `penduduk_ribu` | Jumlah penduduk | ribu jiwa |
| `laju_pertumbuhan_persen` | Laju pertumbuhan penduduk per tahun | % |
| `persentase_penduduk` | Porsi dari total penduduk Indonesia | % |
| `kepadatan_per_km2` | Kepadatan penduduk | jiwa per km² |
| `rasio_jenis_kelamin` | Jumlah laki-laki per 100 perempuan | - |

## raw/penduduk_provinsi_2024_bps_mentah.csv

Versi mentah dari tabel yang sama, sesuai tampilan BPS: pemisah titik koma, format angka Indonesia, dan baris total masih ada. Sengaja disimpan untuk latihan membersihkan data di notebook `03`.

## Catatan pemakaian

Saat memakai ulang data ini, cantumkan BPS sebagai sumber. Untuk ketentuan lengkap, lihat syarat dan ketentuan di situs BPS.
