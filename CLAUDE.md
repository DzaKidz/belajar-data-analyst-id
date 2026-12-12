# CLAUDE.md

Panduan proyek untuk Claude Code dan kontributor.

## Tentang proyek

`belajar-data-analyst-id`: kumpulan notebook Jupyter gratis untuk belajar analisis data dengan Python, berbahasa Indonesia, memakai data asli Indonesia (BPS, data.go.id), dan bisa dijalankan langsung di Google Colab.

Target pembaca ada dua jalur:
- **Jalur A:** belum bisa Python sama sekali. Mulai dari notebook `01`.
- **Jalur B:** sudah paham variabel, list, dict, perulangan, dan if. Mulai dari notebook `02`.

**Bahasa:** Materi tetap berbahasa Indonesia. Orang luar cukup dilayani lewat bagian About (English) di README. Terjemahan penuh hanya dipertimbangkan kalau ada banyak permintaan lewat issue.

## Struktur

```
notebooks/       materi utama, disimpan DENGAN output
latihan/         soal latihan, disimpan TANPA output
kunci-jawaban/   pembahasan latihan, disimpan DENGAN output
data/            dataset bersih + data/raw/ untuk data mentah
data/README.md   catatan sumber, tanggal ambil, dan perubahan tiap dataset
gambar/          gambar pratinjau untuk README.md
```

## Roadmap materi

| No | Topik | Status |
|---|---|---|
| 00 | Kenalan dengan Google Colab | Selesai |
| 01 | Python dasar untuk data (Jalur A) | Selesai (+ latihan + kunci) |
| 02 | Pandas: mengenal data | Selesai (+ latihan + kunci) |
| 03 | Membersihkan data mentah (pakai `data/raw/penduduk_provinsi_2024_bps_mentah.csv`: sep `;`, desimal `,`, ribuan `.`, ada baris total "Indonesia") | Selesai (+ latihan + kunci) |
| 04 | Filter, groupby, merge | Selesai (+ latihan + kunci) |
| 05 | Statistik deskriptif dan EDA | Selesai (+ latihan + kunci) |
| 06 | Visualisasi (matplotlib, seaborn) | Selesai (+ latihan + kunci) |
| 07 | Data deret waktu (inflasi BPS) | Selesai (+ latihan + kunci) |
| 08 | SQL dasar di Colab (DuckDB) | Selesai (+ latihan + kunci) |
| 09 | Proyek akhir end-to-end | Selesai (+ panduan proyek mandiri, sengaja tanpa kunci jawaban) |

Saat notebook baru selesai, perbarui tabel ini dan tabel "Daftar materi" di `README.md`.

## Aturan menulis notebook

- Bahasa Indonesia santai tapi jelas, seperti menjelaskan ke teman. Istilah teknis tetap bahasa Inggris (DataFrame, missing value, groupby), dijelaskan saat pertama muncul.
- Tanpa em dash dan tanpa emoji.
- Satu notebook, satu konsep utama.
- Sel pertama: judul `# NN. Judul`, badge Open in Colab, daftar "Setelah notebook ini, kamu bisa:", dan prasyarat.
- Setiap output kode diikuti penjelasan cara membacanya dan insight-nya. Jelaskan "kenapa", bukan cuma "bagaimana".
- Bagian akhir: "Cek pemahaman" (pakai `<details>`), tabel "Ringkasan", lalu "Selanjutnya" dengan tautan ke latihan.
- Latihan: 4 sampai 5 soal, soal terakhir berupa tantangan. Kunci jawaban menjelaskan jebakan kecil (contoh: `>` vs `>=`).
- Nama file: `NN_topik_singkat.ipynb`.
- Tautan di dalam notebook memakai alamat lengkap (Colab untuk `.ipynb`, GitHub untuk file lain), bukan relatif seperti `../latihan/...`, supaya tetap jalan setelah disalin ke Drive.

## Pola memuat data

Setiap notebook memuat data dengan pola ini supaya jalan di Colab dan di lokal:

```python
URL = "https://raw.githubusercontent.com/<akun>/belajar-data-analyst-id/main/data/<file>.csv"
try:
    df = pd.read_csv(URL)
except Exception:
    df = pd.read_csv("../data/<file>.csv")
```

Badge Colab: `https://colab.research.google.com/github/<akun>/belajar-data-analyst-id/blob/main/<path>.ipynb`

## Aturan data

- Hanya data asli dengan sumber jelas. Hindari dataset klise (Titanic, Iris).
- Setiap dataset baru wajib dicatat di `data/README.md`: sumber, tautan, tanggal ambil, perubahan, kamus kolom.
- Jangan pernah mengarang atau memperkirakan angka. Kalau data tidak bisa diambil, bilang saja.
- Klaim di teks notebook (misalnya "5 provinsi teratas menampung lebih dari separuh penduduk") harus dicek dengan kode dulu.

## Verifikasi sebelum commit

Jalankan ulang notebook dari atas sampai bawah:

```bash
jupyter nbconvert --to notebook --execute --inplace notebooks/NN_nama.ipynb
```

Untuk notebook latihan, jalankan di salinan sementara untuk memastikan sel pemuat data jalan, lalu simpan versi aslinya tanpa output.

## Commit

Satu commit untuk satu perubahan yang bermakna (satu notebook beserta latihan dan kuncinya, atau satu dataset). Pesan commit dalam bahasa Indonesia, contoh: `Tambah notebook 03: membersihkan data mentah`. Jangan memalsukan tanggal commit.
