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

## kemiskinan_provinsi_2024.csv

Data kemiskinan 38 provinsi di Indonesia, periode Maret 2024.

- **Sumber:** Badan Pusat Statistik (BPS), tabel *Jumlah dan Persentase Penduduk Miskin Menurut Provinsi, 2024* (Susenas Maret 2024)
- **Tautan:** https://www.bps.go.id/id/statistics-table/3/UkVkWGJVZFNWakl6VWxKVFQwWjVWeTlSZDNabVFUMDkjMw==/jumlah-dan-persentase-penduduk-miskin-menurut-provinsi--2024.html?year=2024
- **Diambil:** 13 Desember 2026

**Perubahan dari data asli:**
- Hanya kolom periode Maret yang diambil, karena sebagian data September tidak tersedia untuk Papua Selatan, Papua Tengah, dan Papua Pegunungan
- Nama kolom diubah menjadi huruf kecil tanpa spasi
- Format angka Indonesia (`1.228,01`) diubah ke format standar (`1228.01`)
- Baris total "Indonesia" dihapus
- Kolom `pulau` **ditambahkan sendiri** untuk latihan `groupby`, bukan bagian dari tabel BPS

| Kolom | Arti | Satuan |
|---|---|---|
| `provinsi` | Nama provinsi | - |
| `pulau` | Kelompok pulau (6 kelompok) | - |
| `garis_kemiskinan_rp` | Batas pengeluaran per orang per bulan. Penduduk di bawah batas ini tergolong miskin | rupiah |
| `penduduk_miskin_ribu` | Jumlah penduduk miskin | ribu jiwa |
| `persentase_miskin` | Porsi penduduk miskin dari penduduk provinsi itu | % |

**Catatan:** jangan menghitung ulang persentase kemiskinan dengan membagi `penduduk_miskin_ribu` dengan `penduduk_ribu` dari `penduduk_provinsi_2024.csv`. Hasilnya bisa jauh berbeda dari angka resmi (contoh: Papua Tengah 20,9%, padahal angka resminya 29,76%). Pakai `persentase_miskin`.

## raw/kemiskinan_provinsi_2024_bps_mentah.csv

Versi mentah dari tabel di atas, sesuai tampilan BPS: pemisah titik koma, format angka Indonesia, baris total masih ada, dan periode September ikut disertakan. Tanda `...` berarti data tidak tersedia.

## raw/kemiskinan_kota_desa_2024_bps_mentah.csv

Persentase penduduk miskin 2024 di perkotaan, perdesaan, dan keduanya (kolom `Jumlah`), untuk Maret dan September.

- **Sumber:** Badan Pusat Statistik (BPS), tabel *Persentase Penduduk Miskin (P0) Menurut Provinsi dan Daerah (Persen), 2024*
- **Tautan:** https://www.bps.go.id/id/statistics-table/2/MTkyIzI=/persentase-penduduk-miskin--p0--menurut-provinsi-dan-daerah.html (pilih tahun 2024)
- **Diambil:** 13 Desember 2026

**Perubahan dari data asli:**
- Judul kolom yang bertingkat digabung menjadi satu baris (contoh: `Perkotaan - Maret`)
- Kolom "Tahunan" dihapus karena semua isinya kosong

Nama provinsi sengaja dibiarkan seperti aslinya (huruf besar, ada yang disingkat seperti `KEP. RIAU`) untuk latihan `merge` di notebook `04`. Tanda `-` pada kolom perdesaan DKI Jakarta berarti nilainya tidak ada.

## Catatan pemakaian

Saat memakai ulang data ini, cantumkan BPS sebagai sumber. Untuk ketentuan lengkap, lihat syarat dan ketentuan di situs BPS.
