# Miqat Quest

Alarm salat 5 menit sebelum azan. Alarm baru mati setelah menyelesaikan tantangan ilmu falak ringan. Dilengkapi jadwal salat (hisab ephemeris Meeus), kiblat, doa, tasbih, mode khatam, masjid, Asmaul Husna, dan kalender Hijriah.

Dina Umrasita Abrarah (202414011)

## Cara membuat APK (tanpa Android Studio)
1. Buat repositori baru di GitHub, lalu unggah **semua isi folder ini** (termasuk folder `.github` dan `www`).
2. Buka tab **Actions**, pilih **Build APK**, klik **Run workflow** (atau otomatis jalan setiap push ke `main`).
3. Setelah hijau (sekitar 5-10 menit), buka run tersebut, unduh **MiqatQuest-apk** dari bagian Artifacts, ekstrak.
4. Kirim `app-debug.apk` ke HP Android, izinkan instal dari sumber tidak dikenal, lalu instal.
5. Saat pertama dibuka, izinkan notifikasi, lokasi, dan alarm.

## Cara mengedit
Semua tampilan dan logika ada di `www/index.html`. Ubah file itu, push lagi, lalu bangun ulang APK.

## Catatan
- Alarm dijadwalkan untuk 7 hari ke depan setiap aplikasi dibuka. Buka aplikasi minimal seminggu sekali.
- Alarm berbunyi lewat notifikasi berprioritas tinggi. Ketuk notifikasi untuk membuka tantangan. Alarm layar penuh yang tidak bisa digeser perlu kode Android native (tahap lanjutan).
- Matikan penghematan baterai untuk aplikasi ini agar alarm tepat waktu.
- Teks Al-Qur'an dan doa perlu diperiksa oleh orang yang paham sebelum dirilis.
