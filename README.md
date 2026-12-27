# Kost Bu Yayuk · 3D

Rekonstruksi rumah kos dua lantai di Malang berdasarkan denah berukuran meter dan video *time-lapse*. Jelajahi koridor, lihat tata letak 18 kamar, atau buka model di Blender untuk mengubah bangunan dan perabotnya.

[**Unduh proyek (ZIP)**](https://github.com/nhaidaar/yayuk-3d/archive/refs/heads/main.zip) · [**Lihat denah kedua lantai**](Kost-Yayuk-Detail/Denah.png) · [**Buka catatan model**](Kost-Yayuk-Detail/Model-notes.md)

<p>
  <a href="Kost-Yayuk-Detail/Renders/Bangunan.png"><img src="Kost-Yayuk-Detail/Renders/Bangunan.png" width="49%" alt="Tampak bangunan dari depan, dengan atap genteng dan blok dua lantai di belakang"></a>
  <a href="Kost-Yayuk-Detail/Renders/Kamar-C.png"><img src="Kost-Yayuk-Detail/Renders/Kamar-C.png" width="49%" alt="Ilustrasi kamar C dengan tempat tidur, lemari, dan jendela"></a>
</p>

## Mulai tanpa Blender

Ekstrak ZIP, lalu masuk ke folder [`Kost-Yayuk-Detail`](Kost-Yayuk-Detail/). Buka berkas HTML dari komputer dengan peramban. Galeri dan tur 360° bisa digunakan tanpa server atau koneksi internet.

| Ingin melakukan apa? | Berkas yang dibuka | Cara menggunakan |
| --- | --- | --- |
| Melihat sekeliling dari dalam bangunan | `POV.html` | Seret gambar untuk menoleh. Klik panah atau **Pilih lokasi** untuk berpindah di antara 10 titik pandang. |
| Melihat kamar tertentu | `Lihat.html` | Pilih lantai, lalu klik huruf atau nomor kamar pada denah. Klik gambar untuk memperbesar. |
| Menonton tur dari teras ke lantai atas dan dua kamar | `Tur.mp4` | Putar video 58 detik. Penanda oranye menunjukkan posisi dan arah kamera pada denah. |

**Coba rute ini.** Dari koridor depan, pilih **Selasar → Jemuran → Koridor belakang → Tempat cuci**. Putar pandangan ke tangga, lalu pilih **Naik ke lantai 2**. Dari sana, buka **Pilih lokasi** dan pilih **Kamar 10**.

Tur 360° mencakup enam area bersama dan kamar A, C, 1, serta 10. Galeri mencakup seluruh kamar dan 15 sudut bangunan. Pertahankan folder [`Renders/`](Kost-Yayuk-Detail/Renders/) di samping `Lihat.html` agar semua gambar tampil.

## Menjelajah dan menyunting di Blender

Berkas utama proyek adalah [`Kost-Yayuk-Detail.blend`](Kost-Yayuk-Detail/Kost-Yayuk-Detail.blend). Model sudah diuji di Blender 5.3.1 dan bisa dibuka tanpa memasang add-on. Aktifkan **Load UI** saat membuka berkas agar susunan tab ikut dimuat.

| Tab | Fungsi |
| --- | --- |
| **Jalan** | Mulai dari koridor depan dan bergerak bebas dengan **Walk Navigation**. |
| **Tur** | Tekan tombol putar pada linimasa untuk mengikuti 13 bagian tur pada 24 fps. |
| **Kamar** | Pindah kamera dengan menggeser linimasa. Kamar A mulai di frame 1, C di 81, kamar 1 di 241, dan kamar 10 di 601. |
| **Denah 1** | Lihat kamar A–F di bagian depan dan 1–6 di bagian belakang. Jalan berada di sisi bawah denah. |
| **Denah 2** | Lihat kamar 7–12 di atas bangunan belakang. |

Untuk berjalan sendiri, buka **Jalan**, arahkan kursor ke tampilan 3D, tekan **F3**, ketik **Walk Navigation**, lalu tekan **Enter**.

- Gerakkan tetikus untuk menoleh. Gunakan **W A S D** untuk bergerak, **E** untuk naik, dan **Q** untuk turun.
- Klik kiri untuk menetapkan posisi atau tekan **Esc** untuk kembali ke titik awal.
- Mode ini memungkinkan kamera menembus dinding. Untuk langsung melihat isi kamar, gunakan [indeks kamera kamar](Kost-Yayuk-Detail/Model-notes.md#bedroom-index).

Gambar galeri dan panorama dirender dengan Cycles. Video menggunakan tampilan solid Blender agar rute dan arah kamera mudah diikuti.

## Skala dan batas rekonstruksi

Satu unit Blender setara dengan satu meter. Angka pada denah dipakai sebagai ukuran bersih antardinding. Jika proporsi gambar berbeda dengan angka yang tertulis, model mengikuti angka tersebut.

| Kamar | Dimensi | Luas |
| --- | ---: | ---: |
| A | 4 × 3,5 m | 14 m² |
| B dan F | 3 × 2 m | 6 m² |
| C, E, dan 2–12 | 3 × 3 m | 9 m² |
| D | 3,5 × 3 m | 10,5 m² |
| 1 | 3 × 1,8 m | 5,4 m² |

Model mencakup sekitar **11,66 × 25,79 m** termasuk halaman depan. Tebal dinding utama diasumsikan 12 cm dan jarak antarlantai diperkirakan 3,48 m. Ruang tanpa nomor di samping kamar E dibiarkan kosong dan tidak masuk hitungan 18 kamar.

Video sumber tidak memperlihatkan interior kamar tidur. Susunan perabot, kamar mandi dalam, sebagian atap, dan detail tangga merupakan perkiraan. Ukuran bangunan sebenarnya perlu diperiksa di lokasi sebelum digunakan untuk pekerjaan konstruksi.

## Kontribusi

Gunakan berkas Blender utama untuk perubahan geometri. Saat mengusulkan koreksi, sebutkan lantai, nama ruang atau objek, dasar perubahan, dan sertakan tampilan sebelum serta sesudah bila memungkinkan. Perbarui gambar yang terdampak dan uji kembali tautan di galeri.

Lihat [catatan teknis](Kost-Yayuk-Detail/Model-notes.md) untuk metode rekonstruksi dan [daftar objek](Kost-Yayuk-Detail/Object-register.md) untuk membedakan hasil pengukuran dari video, estimasi, dan interpretasi. Proses pemodelan dibantu oleh [blender-anything](https://github.com/TiElixir/blender-anything).

Denah sumber, rekaman asli, dan lembar perbandingan yang memuat cuplikan video disimpan di luar repo. Hindari menyertakan kontak pribadi, alamat lengkap, atau gambar penghuni dalam kontribusi.

## Lisensi

Lisensi untuk model, render, dan kode penampil belum ditetapkan.
