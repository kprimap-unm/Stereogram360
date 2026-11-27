# Stereogram360

BUKU PANDUAN PENGGUNAAN APLIKASI
Stereogram 360
Stereoscopic 360 VR Viewer Berbasis Web
Live : https://risetmr.jtikunm.com/stereogram360/

----------------------------------------------------------------------------
INSTALASI
A - Download stereogram_360_vr_viewer.html
B - Buka stereogram_360_vr_viewer.html dengan web browser
----------------------------------------------------------------------------

1.  Pengenalan Aplikasi
Stereogram 360 adalah aplikasi penampil gambar panorama 360° stereoskopik berbasis peramban web (browser) yang dirancang untuk menghadirkan pengalaman Virtual Reality (VR) secara instan tanpa perlu menginstal aplikasi tambahan. Layar perangkat dibagi menjadi dua bagian simetris (50% sisi kiri dan 50% sisi kanan), di mana masing-masing sisi merender bola langit (skysphere) independen untuk mata kiri dan mata kanan.
•	Dual Skysphere Independen: Mendukung pemuatan dua gambar equirectangular 360° yang berbeda (Left Eye & Right Eye) untuk menciptakan efek kedalaman 3D (paralaks) yang nyata.
•	Pelacakan Orientasi Gyroscope: Arah pandang kamera otomatis mengikuti gerakan kepala pengguna secara real-time saat ponsel dipasang pada headset VR (seperti Google Cardboard atau VR Box).
•	Kontrol Sentuh & Mouse (Fallback): Dapat tetap digunakan pada komputer desktop/laptop maupun ponsel tanpa sensor gyroscope menggunakan gestur geser (drag).
•	Tekstur Uji Bawaan: Saat pertama kali dibuka, aplikasi langsung memuat panorama uji stereoskopik bawaan sehingga pengguna dapat langsung mencoba fitur VR.
2.  Tampilan Antarmuka di Ponsel & Fungsi Tombol
Gambar di bawah ini menunjukkan tata letak antarmuka Stereogram 360 pada layar ponsel dalam posisi mendatar (lanskap) beserta penanda nomor 1 hingga 8 untuk setiap elemen layar dan tombol kontrol:
 
Gambar 1. Tata letak antarmuka Stereogram 360 pada layar ponsel (mode lanskap) dan penanda tombol.
No.	Nama Elemen / Tombol	Fungsi & Keterangan Penggunaan
1	Header Info & Status Sensor	Menampilkan identitas aplikasi serta status sensor gerak ponsel (Aktif / Tidak Aktif).
2	Area Pandang Mata Kiri	Menampilkan proyeksi skysphere 360° khusus untuk lensa/mata kiri (50% sisi kiri layar).
3	Area Pandang Mata Kanan	Menampilkan proyeksi skysphere 360° khusus untuk lensa/mata kanan (50% sisi kanan layar).
4	Tombol Sembunyikan UI	Menyembunyikan seluruh panel tombol agar layar bersih sebelum ponsel dimasukkan ke headset VR.
5	Upload Gambar Kiri	Membuka galeri/manajer berkas untuk memilih foto equirectangular 360° sisi mata kiri.
6	Upload Gambar Kanan	Membuka galeri/manajer berkas untuk memilih foto equirectangular 360° sisi mata kanan.
7	Aktifkan Gyroscope	Mengaktifkan sensor gerak ponsel (meminta izin akses sensor pada perangkat iOS/Safari & Android).
8	Reset Arah & Fullscreen	Mengembalikan titik pandang kamera ke posisi tengah awal dan memaksimalkan tampilan layar penuh.

3.  Langkah-Langkah Penggunaan
A. Menggunakan Ponsel & Headset VR (Disarankan)
1. Buka Tautan Aplikasi: Jalankan peramban (Google Chrome di Android atau Safari di iPhone) dan akses alamat https://risetmr.jtikunm.com/stereogram360/.
2. Putar Ponsel ke Posisi Lanskap: Aktifkan rotasi otomatis layar ponsel dan miringkan perangkat ke posisi mendatar (landscape) agar tampilan kiri dan kanan terbagi secara proporsional.
3. Unggah Gambar Kiri & Kanan: Ketuk tombol Upload Gambar Kiri (No. 5) untuk memilih foto 360° mata kiri, lalu ketuk Upload Gambar Kanan (No. 6) untuk memilih foto 360° mata kanan.
4. Aktifkan Sensor Gyroscope: Ketuk tombol Aktifkan Gyroscope (No. 7). Jika muncul jendela konfirmasi izin akses orientasi perangkat (khususnya pada iOS/Safari), pilih Izinkan (Allow).
5. Masuk ke Mode Layar Penuh & Sembunyikan UI: Ketuk tombol Fullscreen (No. 8) untuk menghilangkan bilah alamat peramban, lalu ketuk tombol Sembunyikan UI (No. 4) di pojok kanan atas.
6. Pasang ke Headset VR: Masukkan ponsel ke dalam kacamata VR (Google Cardboard/VR Box), sejajarkan garis tengah layar ponsel dengan pembatas lensa headset, dan gerakkan kepala untuk menjelajahi ruang 360°.
B. Menggunakan Komputer Desktop / Laptop
Pada komputer desktop atau laptop yang tidak memiliki sensor gyroscope, pengguna tetap dapat memuat gambar equirectangular kiri dan kanan, lalu mengklik dan menggeser kursor mouse (click & drag) pada area layar untuk memutar sudut pandang kamera 360° ke segala arah.
4.  Spesifikasi Gambar Equirectangular yang Disarankan
•	Proyeksi & Rasio Aspek: Wajib menggunakan proyeksi Equirectangular 360° dengan rasio aspek 2:1 (contoh resolusi: 2048×1024 piksel, 4096×2048 piksel, atau 6000×3000 piksel).
•	Format Berkas: Mendukung format JPG/JPEG, PNG, dan WebP.
•	Pasangan Stereoskopik: Untuk efek 3D terbaik, gunakan dua gambar yang diambil dengan jarak antar-kamera (interpupillary distance / IPD) sekitar 60–65 mm.

Catatan Penting untuk Pengguna iPhone / iPad (iOS)
Sistem operasi iOS mewajibkan akses sensor gerak melalui koneksi aman (HTTPS) serta persetujuan manual pengguna. Pastikan Anda membuka tautan menggunakan protokol https:// dan menekan tombol 'Aktifkan Gyroscope' secara langsung.

5.  Pemecahan Masalah (Troubleshooting)
Kendala yang Dialami	Penyebab Umum	Solusi Penanganan
Kamera tidak bergerak saat ponsel digerakkan	Izin sensor gyroscope belum diberikan atau ponsel tidak memiliki sensor gyro.	Ketuk tombol 'Aktifkan Gyroscope' dan pilih Izinkan. Jika perangkat tidak memiliki gyro, gunakan geseran jari di layar.
Gambar terlihat berbayang / pusing di VR	Posisi gambar mata kiri dan kanan tertukar atau tidak sejajar.	Tukar kembali unggahan gambar pada tombol Upload Kiri dan Upload Kanan, lalu tekan Reset Arah.
Tampilan terlihat gepeng atau terpotong	Foto yang diunggah bukan berasio 2:1 atau layar ponsel masih dalam posisi tegak (portrait).	Gunakan gambar panorama equirectangular rasio 2:1 dan putar ponsel ke posisi mendatar (landscape).
Tombol kontrol menghalangi pandangan VR	Panel UI masih dalam keadaan tampil.	Ketuk ikon sembunyikan UI di pojok kanan atas layar sebelum memasukkan ponsel ke headset VR.

