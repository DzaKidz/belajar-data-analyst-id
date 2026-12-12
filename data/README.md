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

## inflasi_bulanan_2009_2026.csv

Inflasi bulanan (*month-to-month*) nasional, Januari 2009 sampai November 2026 (215 bulan).

- **Sumber:** Badan Pusat Statistik (BPS), tabel *Inflasi Umum, Inti, Harga Diatur Pemerintah, dan Bergejolak Nasional (M-to-M dan Y-to-D), 2009-2026*
- **Tautan:** https://www.bps.go.id/id/statistics-table/1/OTA4IzE=/inflasi-umum--inti--harga-yang-diatur-pemerintah--dan-barang-bergejolak-inflasi-indonesia--2009-2023
- **Diambil:** 13 Desember 2026 (tabel terakhir diperbarui BPS 1 Desember 2026)

**Perubahan dari data asli:**
- Tahun dan bulan digabung menjadi kolom `tanggal` (tanggal 1 di setiap bulan), diurutkan dari yang terlama
- Baris inflasi tahunan dihapus, hanya angka bulanan yang disimpan
- Nilai `~ 0` (harga diatur pemerintah, September 2026) ditulis sebagai `0.00`
- **Baris Maret 2022 dikoreksi.** Lihat penjelasan di bawah

**Koreksi Maret 2022**

Di tabel BPS, keempat angka Maret 2022 sama persis dengan Maret 2021, dan tidak cocok dengan inflasi tahunan 2022 di tabel yang sama (5,51%).

| Kolom | Di tabel BPS | Setelah dikoreksi |
|---|---|---|
| `umum` | 0,08 | 0,66 |
| `inti` | -0,03 | 0,30 |
| `diatur_pemerintah` | 0,02 | 0,73 |
| `bergejolak` | 0,56 | 1,99 |

Sumber angka koreksi:
- Keempat kolom: siaran pers Bank Indonesia 1 April 2022, yang mengutip BPS. https://www.bi.go.id/id/publikasi/ruang-media/news-release/Pages/sp_249422.aspx
- Kolom `umum` juga cocok dengan tabel BPS *Inflasi Bulanan (M-to-M)* tahun 2022. https://www.bps.go.id/id/statistics-table/2/MSMy/inflasi-bulanan-m-to-m-.html

| Kolom | Arti | Satuan |
|---|---|---|
| `tanggal` | Bulan pengamatan | tanggal |
| `umum` | Inflasi semua barang dan jasa | % dibanding bulan sebelumnya |
| `inti` | Inflasi barang dan jasa yang harganya cenderung stabil | % dibanding bulan sebelumnya |
| `diatur_pemerintah` | Inflasi barang dan jasa yang harganya diatur pemerintah, misalnya BBM dan tarif listrik | % dibanding bulan sebelumnya |
| `bergejolak` | Inflasi barang yang harganya mudah naik turun, terutama bahan pangan | % dibanding bulan sebelumnya |

## raw/inflasi_bulanan_2009_2026_bps_mentah.csv

Versi mentah dari tabel di atas, sesuai tampilan BPS: pemisah titik koma, desimal koma, baris tahunan masih ada, dan **kesalahan di Maret 2022 sengaja dibiarkan**. Dipakai di notebook `07` untuk latihan memeriksa data. Jangan dipakai untuk analisis.

## Catatan pemakaian

Saat memakai ulang data ini, cantumkan BPS sebagai sumber. Untuk ketentuan lengkap, lihat syarat dan ketentuan di situs BPS.
