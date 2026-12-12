# Panduan Kontribusi

Terima kasih sudah mau ikut membantu! Kontribusi sekecil apa pun berarti, termasuk memperbaiki satu typo.

## Cara berkontribusi

1. **Fork** repo ini, lalu buat branch baru: `git checkout -b perbaiki-notebook-02`
2. Lakukan perubahan
3. Kirim **pull request** dengan penjelasan singkat apa yang diubah dan kenapa

Untuk perubahan besar seperti notebook baru, buka *issue* dulu supaya kita bisa diskusi arahnya.

## Gaya penulisan materi

- **Bahasa santai tapi jelas.** Tulis seperti menjelaskan ke teman.
- **Istilah teknis tetap bahasa Inggris** (DataFrame, missing value, groupby), karena itu yang dipakai di dunia kerja. Jelaskan artinya saat pertama muncul.
- **Satu notebook, satu konsep utama.**
- **Selalu pakai data asli** dan catat sumbernya di `data/README.md`. Hindari dataset yang sudah terlalu umum seperti Titanic atau Iris.
- **Jelaskan "kenapa", bukan cuma "bagaimana".** Setiap hasil kode sebaiknya diikuti penjelasan cara membacanya.

## Format notebook

- Nama file: `NN_topik_singkat.ipynb`, contoh `03_membersihkan_data.ipynb`
- Sel pertama: judul, tombol *Open in Colab*, dan tujuan belajar
- Sel terakhir: ringkasan dan tautan ke latihan
- Sebelum mengirim, jalankan **Runtime > Restart session and run all** untuk memastikan notebook berjalan dari atas sampai bawah tanpa error
- Notebook materi dan kunci jawaban disimpan **dengan** output, notebook latihan disimpan **tanpa** output
