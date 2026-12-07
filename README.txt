TUYUL PWA v2 — PETUNJUK

PASANG
1. Ekstrak ZIP.
2. Unggah seluruh isi folder TUYUL_PWA_v2 ke GitHub Pages atau hosting HTTPS.
3. Buka alamat HTTPS dari Chrome Android.
4. Pilih menu browser > Tambahkan ke layar utama / Install app.

PAKAI
1. Masukkan tepat 30 atau 31 hasil 4 digit, satu per baris.
2. Tekan ANALISA SEKARANG.
3. Lihat hasil pada tab 4D, 3D, dan 2D.
4. Riwayat analisis tersimpan otomatis di browser/perangkat.
5. Pada riwayat, BUKA untuk melihat hasil lama; PAKAI DATA LAMA untuk mengisi ulang input; SALIN DATA untuk menyalin daftar angka lama.
6. Ganti data lama dengan periode terbaru sebelum analisis berikutnya.

PENYIMPANAN
Data disimpan lokal pada browser/perangkat (localStorage), tidak dikirim ke server. Menghapus data situs/browser dapat menghapus riwayat. Gunakan browser dan perangkat yang sama.

MESIN
Versi ini menerapkan beberapa pendekatan statistik sederhana: frekuensi global/posisional, transisi Markov, smoothing Bayesian, moving window, exponential smoothing, pasangan/triplet, entropy, autocorrelation dan ensemble skor; serta backtesting walk-forward sederhana. Nama metode tidak berarti implementasi setara model riset profesional atau machine learning yang dilatih pada dataset besar. Pembobotan adalah baseline tetap dan belum otomatis belajar dari internet. Monte Carlo penuh tidak dijalankan; estimasi simulasi diwakili distribusi empiris yang digunakan dalam skor.

BATASAN
30–31 data merupakan sampel kecil. Backtesting pada sampel kecil tidak membuktikan akurasi. Jika sumber angka acak dan independen, pola historis tidak menjamin hasil berikutnya. Skor bukan probabilitas atau kepastian.
