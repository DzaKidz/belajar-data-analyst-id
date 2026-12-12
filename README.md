# Belajar Data Analyst (Bahasa Indonesia)

Kumpulan notebook gratis untuk belajar analisis data dengan Python, dari nol sampai bisa menganalisis data sendiri. Semua materi berbahasa Indonesia, memakai **data asli Indonesia**, dan bisa langsung dijalankan di Google Colab tanpa install apa pun.

## About (English)

This is a free collection of notebooks for learning data analysis with Python. The lessons are written in Indonesian and use official Indonesian data from BPS (Statistics Indonesia), but anyone is welcome to follow along with the code. The [`data/`](data/) folder has clean Indonesian datasets you can use, with the source of each one listed in [`data/README.md`](data/README.md).

[![Lisensi Kode: MIT](https://img.shields.io/badge/kode-MIT-blue.svg)](LICENSE)
[![Lisensi Materi: CC BY-SA 4.0](https://img.shields.io/badge/materi-CC%20BY--SA%204.0-lightgrey.svg)](LICENSE-MATERI.md)
[![Jalan di Colab](https://img.shields.io/badge/jalan%20di-Google%20Colab-orange.svg)](https://colab.research.google.com/)

## Contoh yang akan kamu buat

<img src="gambar/kemiskinan_teratas.png" alt="Grafik batang 10 provinsi dengan persentase penduduk miskin tertinggi, Maret 2024. Tujuh di antaranya ada di Maluku dan Papua." width="600">

<img src="gambar/penduduk_vs_kepadatan.png" alt="Scatter plot jumlah penduduk dan kepadatan 38 provinsi dalam skala log. DKI Jakarta jauh di atas pola umum." width="600">

Cara membuat grafik seperti ini, dari memilih jenisnya sampai merapikannya, ada di [notebook `06`](https://colab.research.google.com/github/DzaKidz/belajar-data-analyst-id/blob/main/notebooks/06_visualisasi_data.ipynb).

## Kenapa repo ini?

- **Gratis dan terbuka.** Tidak perlu daftar atau bayar apa pun.
- **Data Indonesia, bukan Titanic.** Semua datanya data resmi dari Badan Pusat Statistik (BPS), lengkap dengan sumbernya.
- **Satu klik langsung jalan.** Setiap notebook punya tombol *Open in Colab*.
- **Belajar sambil praktik.** Notebook `01` sampai `08` punya latihan dan kunci jawaban, lalu ditutup dengan panduan membuat proyekmu sendiri.

## Mulai dari mana?

Buka dulu notebook `00`. Di sana ada tes kecil untuk menentukan jalurmu.

| Jalur | Untuk siapa | Mulai dari |
|---|---|---|
| **A** | Belum pernah belajar Python | Notebook `01` |
| **B** | Sudah paham variabel, list, dict, perulangan, dan if | Notebook `02` |

## Daftar materi

| No | Topik | Notebook | Latihan | Status |
|---|---|---|---|---|
| 00 | Kenalan dengan Google Colab | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DzaKidz/belajar-data-analyst-id/blob/main/notebooks/00_setup_colab.ipynb) | - | Tersedia |
| 01 | Python dasar untuk data | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DzaKidz/belajar-data-analyst-id/blob/main/notebooks/01_python_dasar_untuk_data.ipynb) | [Latihan](latihan/01_latihan.ipynb) | Tersedia |
| 02 | Pandas: mengenal data | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DzaKidz/belajar-data-analyst-id/blob/main/notebooks/02_pandas_mengenal_data.ipynb) | [Latihan](latihan/02_latihan.ipynb) | Tersedia |
| 03 | Membersihkan data mentah | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DzaKidz/belajar-data-analyst-id/blob/main/notebooks/03_membersihkan_data_mentah.ipynb) | [Latihan](latihan/03_latihan.ipynb) | Tersedia |
| 04 | Filter, groupby, dan merge | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DzaKidz/belajar-data-analyst-id/blob/main/notebooks/04_filter_groupby_merge.ipynb) | [Latihan](latihan/04_latihan.ipynb) | Tersedia |
| 05 | Statistik deskriptif dan EDA | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DzaKidz/belajar-data-analyst-id/blob/main/notebooks/05_statistik_deskriptif_eda.ipynb) | [Latihan](latihan/05_latihan.ipynb) | Tersedia |
| 06 | Visualisasi data | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DzaKidz/belajar-data-analyst-id/blob/main/notebooks/06_visualisasi_data.ipynb) | [Latihan](latihan/06_latihan.ipynb) | Tersedia |
| 07 | Data deret waktu | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DzaKidz/belajar-data-analyst-id/blob/main/notebooks/07_data_deret_waktu.ipynb) | [Latihan](latihan/07_latihan.ipynb) | Tersedia |
| 08 | SQL dasar di Colab | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DzaKidz/belajar-data-analyst-id/blob/main/notebooks/08_sql_dasar_duckdb.ipynb) | [Latihan](latihan/08_latihan.ipynb) | Tersedia |
| 09 | Proyek akhir: analisis end-to-end | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DzaKidz/belajar-data-analyst-id/blob/main/notebooks/09_proyek_akhir.ipynb) | [Panduan proyek mandiri](latihan/09_proyek_mandiri.ipynb) | Tersedia |

## Cara pakai

**Di Google Colab (disarankan)**
1. Klik tombol *Open in Colab* di tabel di atas
2. Pilih **File > Simpan salinan di Drive**
3. Jalankan sel satu per satu dengan **Shift + Enter**

**Di komputer sendiri**
```bash
git clone https://github.com/DzaKidz/belajar-data-analyst-id.git
cd belajar-data-analyst-id
pip install -r requirements.txt
jupyter notebook
```

## Struktur repo

```
belajar-data-analyst-id/
├── notebooks/       # materi utama
├── latihan/         # soal latihan per materi
├── kunci-jawaban/   # pembahasan latihan
├── data/            # dataset beserta sumbernya
└── gambar/          # gambar untuk README
```

## Dataset

Semua dataset beserta sumber aslinya tercatat di [`data/README.md`](data/README.md).

## Ikut berkontribusi

Nemu typo, penjelasan yang membingungkan, atau punya ide materi? Buka *issue* atau kirim *pull request*. Panduannya ada di [CONTRIBUTING.md](CONTRIBUTING.md).

Kalau repo ini membantu, kasih bintang supaya lebih banyak orang menemukannya.

## Lisensi

- Kode: [MIT](LICENSE)
- Materi tulisan: [CC BY-SA 4.0](LICENSE-MATERI.md)
- Data: mengikuti ketentuan masing-masing sumber, lihat [`data/README.md`](data/README.md)
