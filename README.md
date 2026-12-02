# IMPLEMENTASI ALGORITMA PEMROGRAMAN ITERATIF UNTUK KLASTERISASI PERSEBARAN TITIK PANAS (HOTSPOT) DI WILAYAH SUMATERA BAGIAN SELATAN MENGGUNAKAN DBSCAN

Repositori ini berisi dataset, *source code* R, laporan, poster, dan presentasi Tugas Besar mata kuliah **Komputasi Statistik**. Penelitian ini mengimplementasikan algoritma *Density-Based Spatial Clustering of Applications with Noise* (DBSCAN) secara mandiri (*from scratch*) menggunakan pendekatan pemrograman iteratif untuk mengelompokkan persebaran titik panas (*hotspot*) di wilayah Sumatera Bagian Selatan.

## Latar Belakang

Kebakaran hutan dan lahan merupakan permasalahan lingkungan yang sering terjadi di wilayah Sumatera Bagian Selatan, khususnya pada musim kemarau. Pemantauan melalui satelit dapat menghasilkan ribuan data titik panas (*hotspot*), tetapi persebaran titik tersebut sulit dianalisis hanya melalui pengamatan visual.

Penelitian ini menggunakan algoritma DBSCAN untuk mengidentifikasi pola konsentrasi titik panas berdasarkan kepadatan lokasi. Algoritma dibangun secara mandiri menggunakan bahasa pemrograman R dengan memanfaatkan perulangan `for` dan `while` berbasis antrean (*queue*).

Selain melakukan klasterisasi, penelitian ini juga menganalisis jumlah klaster, persebaran noise, serta kinerja komputasi berdasarkan waktu eksekusi, jumlah iterasi, dan kebutuhan memori.

## Rumusan Masalah & Tujuan

Rumusan masalah dalam penelitian ini meliputi:

1. Bagaimana mengimplementasikan algoritma DBSCAN secara manual menggunakan perulangan `for` dan `while` di R?
2. Bagaimana proses pencarian tetangga dan perluasan klaster berlangsung pada data hotspot Sumatera Bagian Selatan?
3. Berapa jumlah klaster dan noise yang dihasilkan berdasarkan parameter MinPts dan Eps?
4. Bagaimana ukuran data memengaruhi waktu eksekusi dan aktivitas iterasi algoritma?
5. Bagaimana kebutuhan ruang penyimpanan bertambah, terutama akibat penggunaan matriks jarak?

Tujuan penelitian:

1. Mengimplementasikan DBSCAN secara mandiri menggunakan pemrograman iteratif.
2. Mengidentifikasi pola persebaran dan konsentrasi titik panas di Sumatera Bagian Selatan.
3. Menentukan jumlah klaster dan noise berdasarkan parameter yang telah ditentukan.
4. Mengukur kinerja algoritma berdasarkan waktu eksekusi dan jumlah iterasi.
5. Menganalisis kompleksitas waktu dan ruang serta kebutuhan memori algoritma.

## Data

Penelitian menggunakan data sekunder dari dua sumber utama:

- **NASA FIRMS:** Data titik panas dari sensor VIIRS NOAA-20 dalam format CSV.
- **geoBoundaries:** Data batas administrasi tingkat provinsi (ADM1) Indonesia dalam format GeoJSON.

**Cakupan data:**
- Data awal: 8.290 observasi.
- Data setelah penyaringan spasial: 4.384 titik hotspot.
- Periode pengamatan: Januari–Juli 2026.
- Wilayah penelitian: Sumatera Selatan, Jambi, Bengkulu, dan Lampung.

**Variabel utama:**
- Latitude dan longitude: Koordinat geografis titik panas.
- ShapeName: Nama provinsi.
- Acq_date: Tanggal deteksi.
- FRP (*Fire Radiative Power*): Daya radiasi api.
- Confidence: Tingkat kepercayaan deteksi.

## Metode Analisis

Penelitian ini menggunakan beberapa tahapan analisis:

1. **Preprocessing Data:** Melakukan pemeriksaan struktur, kelengkapan, duplikasi, dan kewajaran data awal.
2. **Penyaringan Spasial:** Menggunakan batas poligon empat provinsi untuk memperoleh 4.384 titik hotspot yang sesuai dengan wilayah penelitian.
3. **Perhitungan Jarak Haversine:** Menghitung jarak geografis antartitik dalam satuan meter melalui matriks jarak berukuran 4.384 × 4.384.
4. **Penentuan Parameter DBSCAN:**
   - MinPts = 9, menggunakan pendekatan logaritmik berdasarkan jumlah observasi.
   - Eps ≈ 9.962,17 meter, ditentukan melalui grafik K-distance dan metode elbow.
5. **Implementasi DBSCAN Iteratif:** Menggunakan perulangan `for` untuk pemindaian seluruh titik dan `while` dengan struktur antrean untuk memperluas klaster.
6. **Evaluasi Kinerja:** Mengukur waktu eksekusi, jumlah iterasi, pemeriksaan tetangga, dan kebutuhan memori.
7. **Analisis Kompleksitas:** Menganalisis kompleksitas waktu dan ruang menggunakan notasi Big-O.

## Temuan Utama (Hasil)

Hasil klasterisasi menggunakan DBSCAN dengan parameter MinPts = 9 dan Eps ≈ 9.962,17 meter menghasilkan:

- **Jumlah klaster:** 58 klaster.
- **Titik terklaster:** 3.852 titik.
- **Titik noise:** 532 titik.
- **Total observasi:** 4.384 titik.

**Persebaran Hotspot Berdasarkan Provinsi:**
- Sumatera Selatan: 2.316 titik.
- Jambi: 1.071 titik.
- Bengkulu: 515 titik.
- Lampung: 482 titik.

**Kinerja Komputasi:**
- Iterasi `for`: 4.384 kali.
- Iterasi `while`: 3.871 kali.
- Rata-rata waktu eksekusi pada pengujian 10 kali dataset penuh: 0,4746 detik.
- Kebutuhan memori matriks jarak: sekitar 146,63 MiB.

**Kompleksitas Algoritma:**
- Kompleksitas waktu: O(n²).
- Kompleksitas ruang keseluruhan: O(n²), terutama akibat penyimpanan matriks jarak.
- Kompleksitas ruang tambahan fungsi setelah matriks tersedia: O(n).

Hasil penelitian menunjukkan bahwa implementasi DBSCAN secara iteratif mampu membentuk klaster hotspot tanpa menggunakan pemanggilan rekursif. Namun, penggunaan matriks jarak penuh masih menjadi keterbatasan ketika ukuran data semakin besar.

## Struktur Repositori

Repositori ini disusun untuk memisahkan setiap berkas penelitian berdasarkan jenisnya:

- `data/` : Berisi dataset yang digunakan dalam penelitian.
- `Kode_R/` : Berisi *source code* R untuk preprocessing, implementasi DBSCAN, visualisasi, dan pengujian kinerja.
- `Laporan/` : Berisi laporan lengkap Tugas Besar dalam format PDF.
- `Poster/` : Berisi poster hasil penelitian.
- `PPT/` : Berisi slide presentasi Tugas Besar.
- `Video/` : Berisi video presentasi atau dokumentasi pengerjaan.
- `README.md` : Dokumentasi utama repositori.

## Cara Menjalankan Script

1. Clone repositori ini:
   `git clone https://github.com/shafadelailaaz/Tugas-Besar-Komputasi-Statistik-Kelompok-5_RB.git`
2. Buka file script R menggunakan RStudio.
3. Pastikan R dan seluruh package yang dibutuhkan telah terinstal.
4. Sesuaikan lokasi file dataset apabila diperlukan.
5. Jalankan script sesuai urutan tahapan analisis untuk memperoleh hasil preprocessing, perhitungan jarak, klasterisasi DBSCAN, dan evaluasi kinerja.

## Anggota Kelompok 5 (Kelas RB)

1. Anggun Nita (124450009)
2. Manuel Frederika (124450039)
3. Muhammad Rizaldi (124450093)
4. Shafa Delaila Azzahra (124450124)

---

*Dibuat untuk memenuhi Tugas Besar Mata Kuliah Komputasi Statistik, Program Studi Sains Data, Fakultas Sains, Institut Teknologi Sumatera (2026).* 
