# IHSG Monte Carlo Simulator

Dashboard interaktif untuk pemodelan dan simulasi harga penutupan IHSG menggunakan Rantai Markov dan Simulasi Monte Carlo.

## Cara menggunakan
- Buka alamat GitHub Pages setelah situs dipublikasikan.
- Dataset `IHSG_2010-2017.csv` dimuat otomatis saat dashboard dibuka.
- Klik **Jalankan simulasi** untuk menghasilkan grafik, matriks transisi, dan metrik evaluasi.
- Pengguna juga dapat memilih file CSV lain melalui tombol **Choose File**.

## Isi repository
- `index.html`: aplikasi dashboard.
- `IHSG_2010-2017.csv`: dataset IHSG periode 2010–2017.

Dashboard berjalan di browser dan tidak membutuhkan backend. Semua proses simulasi dilakukan pada browser pengguna. Hasil bergantung pada dataset dan parameter yang dipilih.
