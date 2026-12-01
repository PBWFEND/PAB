# Template Dokumentasi Penggunaan

Gunakan template ini untuk menyusun `dokumentasi-penggunaan.md` pada Tugas 15. Dokumentasi ini berbeda dari laporan project: laporan menjelaskan kebutuhan, keputusan, dan hasil pengujian, sedangkan dokumentasi penggunaan membantu orang lain menyiapkan dan menjalankan aplikasi.

## 1. Ringkasan Aplikasi

| Bagian | Isi |
|:-------|:----|
| Nama aplikasi | |
| Masalah yang diselesaikan | |
| Pengguna utama | |
| Fungsi utama | |
| Versi yang didokumentasikan | contoh: `1.0.0-rc.1` |

## 2. Prasyarat

| Kebutuhan | Versi atau ketentuan | Cara memeriksa |
|:----------|:---------------------|:---------------|
| Flutter SDK | | `flutter --version` |
| Dart | | `dart --version` |
| Android SDK | | `flutter doctor` |
| Emulator atau perangkat | | `flutter devices` |
| Akses API | | |
| Akun uji | | |

## 3. Cara Menjalankan

Tulis perintah yang benar-benar dijalankan pada environment bersih.

```bash
git clone <url-repository>
cd <folder-repository>
git checkout <nim>
cd <folder-project>
flutter pub get
flutter analyze
flutter test
flutter run -d chrome
flutter run -d <id_perangkat>
```

Untuk membuat build:

```bash
flutter build apk --release
```

Sertakan catatan hasil setiap perintah, termasuk peringatan yang muncul.

## 4. Akun dan Data Uji

| Jenis | Nilai | Keterangan |
|:------|:------|:-----------|
| Akun uji | | Gunakan akun khusus pengujian, bila diperlukan |
| Kredensial uji | | Jangan cantumkan nilai rahasia di dokumen atau repository |
| Data awal | | Cara memuat atau mengatur ulang |

Jangan menulis token, kata sandi asli, atau data pribadi.

## 5. Alur Penggunaan

Tulis langkah utama beserta tangkapan layar.

| Langkah | Tindakan | Hasil yang terlihat | Tangkapan layar |
|:--------|:---------|:--------------------|:----------------|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |
| 5 | | | |

## 6. Konfigurasi

| Konfigurasi | Lokasi | Nilai contoh | Keterangan |
|:------------|:-------|:-------------|:-----------|
| Alamat API | | | |
| Permission | | | |
| Variabel lain | | | |

## 7. Batasan

| Batasan | Penjelasan | Target yang sudah diuji | Target yang belum diuji |
|:--------|:-----------|:------------------------|:------------------------|
| | | | |

Tulis batasan apa adanya. Jangan menyatakan aplikasi berjalan pada target yang belum diuji.

## 8. Pemecahan Masalah

| Gejala | Kemungkinan penyebab | Tindakan |
|:-------|:---------------------|:---------|
| | | |
| | | |
| | | |

## 9. Versi

| Komponen | Versi |
|:---------|:------|
| Aplikasi | |
| Flutter | |
| Dart | |
| Tanggal dokumentasi | |

## 10. Daftar Periksa Dokumentasi

- [ ] Perintah dapat dijalankan dari awal tanpa langkah tersembunyi.
- [ ] Nama berkas dan folder sesuai repository.
- [ ] Data atau akun uji dijelaskan tanpa mengungkap kredensial asli.
- [ ] Tangkapan layar sesuai versi aplikasi yang diuji.
- [ ] Batasan pengujian ditulis apa adanya.
- [ ] Tidak ada token, kata sandi asli, atau data pribadi.
- [ ] Satu orang selain penulis pernah mencoba mengikuti dokumentasi ini.
