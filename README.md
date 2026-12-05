# AquaMatch

Sistem pakar berbasis web untuk menyaring pilihan ikan hias air tawar dan predator berdasarkan kondisi akuarium. Setiap kartu menyajikan satu alternatif pemeliharaan. Beberapa kartu yang muncul bersama tidak menunjukkan bahwa spesies tersebut boleh dicampur.

**Radja Amarullah · 241011401772 · 05TPLP013**  
Teknik Informatika, Fakultas Ilmu Komputer, Universitas Pamulang. Proyek individu Kecerdasan Buatan, 2026. Dosen pengampu Hardiansyah S.Kom., M.M., M.Kom.

## Menjalankan konsultasi

1. Buka [AquaMatch di GitHub Pages](https://radjaamr.github.io/AquaMatch.github.io/).
2. Isi seluruh pertanyaan, lalu tekan **Lihat rekomendasi**.
3. Baca ID aturan, alasan, dan catatan perawatan pada setiap kartu. Tekan **Isi ulang** untuk memulai kasus berikutnya.

Untuk menjalankan secara lokal, unduh ZIP repositori, ekstrak, lalu buka `index.html` dengan peramban modern yang mengaktifkan JavaScript. Aplikasi menggunakan HTML, CSS, dan JavaScript bawaan peramban. Tidak ada paket yang perlu dipasang. Alternatif menggunakan Git:

```sh
git clone https://github.com/radjaamr/AquaMatch.github.io.git
cd AquaMatch.github.io
```

## Membaca kode

Di `index.html`, cari `fishRules` untuk data tujuh spesies, `infer(facts)` untuk mesin inferensi, `renderCard(fish)` untuk penjelasan hasil, serta penangan `submit` dan `reset` untuk validasi dan pengulangan. Ketiganya masih berada pada halaman yang sama. Berkas `AquaMatch_Rapi_1_File.html` adalah salinan halaman pada revisi yang diperiksa.

## Fakta konsultasi

| Masukan | Satuan atau pilihan | Fungsi dalam keputusan |
| --- | --- | --- |
| Volume air | 1–10.000 liter (L) | Dibandingkan dengan volume minimum spesies. |
| Suhu air | 0–45 °C | Diperiksa terhadap batas bawah dan atas spesies. |
| Panjang akuarium | 1–1.000 cm | Memeriksa panjang minimum secara terpisah dari volume. |
| Lebar akuarium | 1–1.000 cm | Memeriksa lebar minimum dasar akuarium. |
| Kategori ikan | Hias, predator, atau semua | Membatasi profil berdasarkan kategori yang diminati. |
| Pengalaman | Pemula atau berpengalaman | Profil predator mensyaratkan pengalaman. |
| Rencana pemeliharaan | Sendiri, kelompok, atau belum ditentukan | Mencocokkan rencana dengan pola tiap spesies. |
| Ikan kecil atau udang | Ada, tidak ada, atau tidak tahu | Predator hanya lolos bila dipastikan tidak ada. |
| Filter | Ya atau tidak | Prasyarat pertama R0. |
| Siklus akuarium | Ya atau tidak | Prasyarat kedua R0. |

## Aturan IF–THEN

**R0.** Jika filter tidak berfungsi atau kematangan siklus belum dipastikan, hentikan inferensi dengan status `not_ready`. Jika keduanya siap, periksa seluruh profil berikut satu kali.

| ID | Spesies | V min. (L) | P × L min. (cm) | Suhu (°C) | Pola |
| --- | --- | --- | --- | --- | --- |
| R1 | Cupang · Betta splendens | 25 | 40 × 25 | 24–28 | Sendiri |
| R2 | Guppy · Poecilia reticulata | 60 | 60 × 30 | 24–28 | Kelompok |
| R3 | Platy · Xiphophorus maculatus | 60 | 60 × 30 | 23–27 | Kelompok |
| R4 | Zebra danio · Danio rerio | 80 | 90 × 30 | 20–25 | Kelompok |
| R5 | Oscar · Astronotus ocellatus | 400 | 150 × 60 | 24–28 | Sendiri |
| R6 | Palmas Senegal · Polypterus senegalus | 400 | 150 × 60 | 24–28 | Sendiri |
| R7 | Redtail puffer · Carinotetraodon irrubesco | 60 | 60 × 30 | 22–28 | Sendiri |

Untuk setiap baris, **jika** kategori, volume minimum, panjang minimum, lebar minimum, rentang suhu inklusif dan pola pemeliharaan cocok, **maka** masukkan spesies ke hasil. R1–R4 berkategori hias. R5–R7 berkategori predator dan menambahkan dua syarat sekaligus, yaitu pengguna berpengalaman dan dipastikan tanpa ikan kecil atau udang. Pilihan kategori “semua” menerima kedua kategori, dan pilihan pola “belum ditentukan” menerima kedua pola.

## Penelusuran dan penjelasan hasil

A = 450 L, 25 °C, 150 × 60 cm, predator, berpengalaman, sendiri, tanpa ikan kecil atau udang, filter berfungsi, siklus matang.

B = 60 L, 25 °C, 60 × 30 cm, hias, pemula, kelompok, tanpa ikan kecil atau udang, filter berfungsi, siklus matang.

1. Untuk A, sepuluh masukan terisi dan empat angka berada pada rentang valid. R0 mengizinkan pemeriksaan spesies.
2. R1–R4 gugur pada kategori. R5, R6 dan R7 lolos seluruh syarat sehingga statusnya `matched`. Kartu menampilkan nama spesies, ID aturan aktif dan syarat yang dipenuhi.
3. Ubah hanya panjang menjadi 149 cm. R5 dan R6 memerlukan minimal 150 cm. R7 memerlukan minimal 60 cm sehingga tinggal satu kartu redtail puffer.
4. Pada A, ubah hanya pengalaman menjadi pemula. Seluruh predator gugur dan status menjadi `none`. Pesan tanpa hasil bersifat umum. Rincian penggugur per kandidat dapat ditelusuri melalui tabel aturan.

Pendekatan ini merupakan *forward chaining* sederhana dari fakta ke kesimpulan. Setiap profil dievaluasi satu kali sesudah R0. Sistem tidak menggunakan skor, bobot kepastian, atau pengurutan kandidat.

## Bukti pengujian

Berikut hasil pengujian 28 November 2026 pada salinan halaman publik di Chromium 131.0.6778.0. Setiap variasi dimulai dari A atau B, tanpa mewarisi perubahan kasus sebelumnya.

### Pengujian fungsi inferensi

| Skenario | Masukan | Hasil yang diharapkan | Hasil aktual | Status |
| --- | --- | --- | --- | --- |
| F01 Dasar predator | A | R5, R6, R7 | R5, R6, R7 | Sesuai |
| F02 Pengalaman | A, pemula | none | none | Sesuai |
| F03 Penghuni | A, ada ikan kecil/udang | none | none | Sesuai |
| F04 Penghuni | A, penghuni tidak diketahui | none | none | Sesuai |
| F05 Panjang | A, 149 cm | R7 | R7 | Sesuai |
| F06 Filter | A, filter tidak berfungsi | not_ready | not_ready | Sesuai |
| F07 Siklus | A, siklus belum matang | not_ready | not_ready | Sesuai |
| F08 Dasar hias | B | R2, R3 | R2, R3 | Sesuai |
| F09 Volume | B, 59,9 L | none | none | Sesuai |
| F10 Suhu | B, 28 °C | R2 | R2 | Sesuai |
| F11 Ruang renang | B, 80 L dan panjang 90 cm | R2, R3, R4 | R2, R3, R4 | Sesuai |
| F12 Pola | B, sendiri | R1 | R1 | Sesuai |

### Pengujian antarmuka

| Skenario | Masukan | Hasil yang diharapkan | Hasil aktual | Status |
| --- | --- | --- | --- | --- |
| U01 Isian kosong | Kirim tanpa isian | Pesan isian wajib | Pesan “Lengkapi semua kolom terlebih dahulu.” | Sesuai |
| U02 Batas angka | B, volume 0 L | Pesan rentang angka | Pesan “Periksa angka” beserta rentang muncul. | Sesuai |
| U03 Predator | A | Tiga kartu | Oscar, palmas Senegal, redtail puffer. | Sesuai |
| U04 Panjang | A, 149 cm | Hanya redtail puffer | Satu kartu redtail puffer. | Sesuai |
| U05 Ikan hias | B | Guppy dan platy | Dua kartu, guppy dan platy. | Sesuai |
| U06 Tanpa hasil | A, penghuni tidak diketahui | Pesan tanpa kecocokan, nol kartu | Pesan “Belum ada ikan …” muncul, nol kartu. | Sesuai |
| U07 Kesiapan | B, filter tidak berfungsi | Peringatan R0, nol kartu | Peringatan R0 muncul, nol kartu. | Sesuai |
| U08 Isi ulang | Tekan “Isi ulang” seusai U07 | Hasil tersembunyi, isian kosong | Hasil tersembunyi dan kesepuluh nilai kosong. | Sesuai |

## Lingkup UAS dan keterbatasan

Kategori A mensyaratkan minimal 10 fakta, 10 aturan, dan 5 kesimpulan. Versi ini memiliki 10 masukan, 7 kesimpulan spesies, dan 8 aturan termasuk R0. Dua aturan tambahan masih diperlukan untuk mencapai batas jumlah aturan. Kartu menampilkan aturan aktif dan syarat yang lolos, sedangkan jejak inferensi lengkap per langkah belum tersedia pada antarmuka. Pengembangan substantif metode dan pemisahan modul fisik masih perlu dibuktikan pada versi berikutnya.

## Sumber dan atribusi

- Implementasi dan ambang spesies mengikuti `fishRules` dalam kode proyek. Seluruh angka adalah batas prototipe yang belum divalidasi pakar. Kualitas air, kebutuhan spesies dewasa, dan kecocokan penghuni tetap memerlukan pemeriksaan tersendiri.
- Poole & Mackworth (2023), [Propositional Definite Clauses](https://artint.info/3e/html/ArtInt3e.Ch5.S3.html), dasar penalaran berbasis aturan.
- OATA, [How to set up and look after a freshwater tank / aquarium](https://ornamentalfish.org/what-we-do/advice-information/care-sheets/caresheets-tropical-freshwater-fish/how-to-set-up-and-look-after-a-freshwater-tank-aquarium/), konteks perawatan dan kesiapan akuarium.
- Dokumen perkuliahan: *Perancangan & Implementasi Aplikasi Sistem Pakar* dan *Lembar Penugasan Ujian Akhir Semester Proyek Pengembangan Aplikasi Cerdas*, terutama bagian 5, 8, 9 dan 12 pada lembar UAS.
- ChatGPT membantu analisis kode, pengujian, penyusunan laporan dan dokumentasi Markdown.
