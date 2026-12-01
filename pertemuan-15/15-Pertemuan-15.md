# Pertemuan 15 — Dokumentasi dan Pengujian Project

| | |
|:--|:--|
| **Minggu** | 15 |
| **Tanggal** | Rabu, 23 Desember 2026 (SI-VIIB) / Sabtu, 26 Desember 2026 (SI-VIIA) |
| **CPMK** | CPMK-5 |
| **Model Pembelajaran** | Project Based Learning / Tugas Project |
| **Stack** | Flutter + Dart, Markdown (dokumentasi dan catatan pengujian) |
| **Milestone** | M9 — Dokumentasi dan Evaluasi Project |

> **Catatan penting:** Pertemuan 15 berfokus pada pengerjaan dan pengumpulan Tugas 15 secara individu melalui repository kelas. Tugas mencakup dokumentasi penggunaan, pemetaan kebutuhan ke fitur, catatan pengujian, bukti hasil pengujian, serta daftar tindak lanjut. Tidak ada presentasi atau demonstrasi langsung.
>
> **Batas cakupan:** Pertemuan ini tidak menambah fitur baru. Fokusnya adalah memeriksa project yang sudah dikembangkan, mencatat hasil pengujian, melengkapi dokumentasi, dan menentukan perbaikan sebelum UAS. Finalisasi dan pengumpulan project akhir dilakukan pada Pertemuan 16.

---

## Daftar Isi

- [Pertemuan 15 — Dokumentasi dan Pengujian Project](#pertemuan-15--dokumentasi-dan-pengujian-project)
  - [Daftar Isi](#daftar-isi)
  - [1. Keterkaitan Pertemuan dengan RPS OBE](#1-keterkaitan-pertemuan-dengan-rps-obe)
  - [2. Capaian Pembelajaran Pertemuan](#2-capaian-pembelajaran-pertemuan)
  - [3. Pemantik Kasus: Project Sulit Dinilai tanpa Dokumentasi dan Bukti Pengujian](#3-pemantik-kasus-project-sulit-dinilai-tanpa-dokumentasi-dan-bukti-pengujian)
  - [4. Menyusun Dokumentasi Penggunaan](#4-menyusun-dokumentasi-penggunaan)
  - [5. Memetakan Kebutuhan dan Keputusan Project](#5-memetakan-kebutuhan-dan-keputusan-project)
  - [6. Menyusun Catatan Pengujian](#6-menyusun-catatan-pengujian)
  - [7. Menyusun Daftar Tindak Lanjut](#7-menyusun-daftar-tindak-lanjut)
  - [8. Pemeriksaan Mandiri Project](#8-pemeriksaan-mandiri-project)
  - [9. Case Based Learning: Bukti Pengujian Belum Lengkap](#9-case-based-learning-bukti-pengujian-belum-lengkap)
  - [10. Aktivitas Kelompok — Tidak Diberlakukan](#10-aktivitas-kelompok--tidak-diberlakukan)
  - [11. Latihan Individu](#11-latihan-individu)
  - [12. Pemanfaatan AI sebagai Coding Assistant](#12-pemanfaatan-ai-sebagai-coding-assistant)
  - [13. Kuis Formatif](#13-kuis-formatif)
  - [14. Keluaran Pembelajaran — Tugas 15](#14-keluaran-pembelajaran--tugas-15)
  - [15. Rubrik Tugas 15](#15-rubrik-tugas-15)
  - [16. Verifikasi Project dan Berkas Tugas](#16-verifikasi-project-dan-berkas-tugas)
  - [17. Persiapan ke Pertemuan 16](#17-persiapan-ke-pertemuan-16)
  - [Referensi Terkait](#referensi-terkait)
  - [Lampiran: Template dan Berkas Pendukung](#lampiran-template-dan-berkas-pendukung)

---

## 1. Keterkaitan Pertemuan dengan RPS OBE

Pertemuan 15 mendukung **CPMK-5**:

> Mahasiswa mampu menghasilkan, mendemonstrasikan, dan mendokumentasikan solusi mobile untuk kebutuhan Sistem Informasi.

Pada Pertemuan 15, kemampuan menghasilkan dan menunjukkan fungsi solusi dinilai melalui project, catatan pengujian, dan bukti yang dikumpulkan. Penilaian tidak dilakukan melalui presentasi atau demonstrasi langsung.

Pada RPS, pertemuan ini dikaitkan dengan **Sub-CPMK-5.1**, yaitu mengintegrasikan fitur menjadi solusi mobile Sistem Informasi. Indikator yang dinilai mencakup fitur utama terintegrasi, alur pengguna konsisten, data dan layanan berjalan, serta dokumentasi tersedia.

```mermaid
timeline
    title Posisi Pertemuan 15 dalam Peta 16 Minggu
    section Implementasi
        Minggu 13 : Testing, debugging, dan perbaikan
        Minggu 14 : Integrasi project dan penyempurnaan UI/UX
    section Dokumentasi dan Pengujian
        Minggu 15 : Tugas dokumentasi, pengujian, dan tindak lanjut (pertemuan ini)
        Minggu 16 : UAS, finalisasi, dan pengumpulan project individu
```

Pertemuan 14 menghasilkan candidate release. Pada Pertemuan 15, mahasiswa memeriksa alur utama, mencatat hasil pengujian, dan menyusun dokumentasi project. Hasil pemeriksaan menjadi dasar perbaikan sebelum pengumpulan UAS pada Pertemuan 16.

Keterkaitan dengan milestone:

| Milestone | Deliverable yang diselesaikan |
|:----------|:------------------------------|
| M8 — Candidate Release | Aplikasi terintegrasi dan build yang dapat dijalankan |
| M9 — Dokumentasi dan Evaluasi Project | Dokumentasi penggunaan, pemetaan kebutuhan, catatan pengujian, dan daftar tindak lanjut |
| M10 — UAS: Pengumpulan Project Individu | Project final, laporan, dokumentasi, dan bukti pengujian |

---

## 2. Capaian Pembelajaran Pertemuan

Setelah mengikuti pertemuan ini, mahasiswa mampu:

| No. | Kemampuan | Indikator |
|:---:|:----------|:----------|
| 1 | Menyusun dokumentasi penggunaan | Petunjuk prasyarat dan menjalankan aplikasi dapat diikuti dari awal |
| 2 | Memetakan kebutuhan ke project | Kebutuhan utama dihubungkan dengan fitur atau halaman yang memenuhi kebutuhan tersebut |
| 3 | Menjelaskan arsitektur project | Hubungan kebutuhan, halaman, model data, dan service dijelaskan melalui diagram atau uraian tertulis |
| 4 | Mencatat hasil pengujian | Catatan memuat skenario, hasil yang diharapkan, hasil aktual, dan bukti yang sesuai |
| 5 | Menyusun tindak lanjut | Temuan pengujian diprioritaskan dan disertai rencana perbaikan sebelum UAS |

---

## 3. Pemantik Kasus: Project Sulit Dinilai tanpa Dokumentasi dan Bukti Pengujian

Sebuah project memiliki beberapa fitur yang sudah berjalan, tetapi repository hanya berisi kode sumber. README tidak menjelaskan prasyarat atau cara menjalankan aplikasi, laporan tidak memetakan fitur ke kebutuhan, dan tidak ada catatan pengujian. Akibatnya, orang lain kesulitan memeriksa hasil project dan membedakan fitur yang sudah diuji dari fitur yang masih berupa rencana.

Pertanyaan pemantik:

1. Informasi apa yang dibutuhkan agar orang lain dapat menjalankan project?
2. Bagaimana menunjukkan fitur yang memenuhi setiap kebutuhan utama?
3. Apa perbedaan hasil yang diharapkan dengan hasil aktual dalam catatan pengujian?
4. Bukti apa yang dapat mendukung hasil pengujian tanpa presentasi langsung?
5. Bagaimana menentukan prioritas perbaikan dari temuan pengujian?

---

## 4. Menyusun Dokumentasi Penggunaan

Dokumentasi penggunaan membantu pengguna lain menyiapkan dan menjalankan aplikasi tanpa bantuan langsung dari pembuatnya. Dokumen ini melengkapi laporan project: laporan menjelaskan proses dan keputusan pengembangan, sedangkan dokumentasi menjelaskan cara menggunakan hasilnya.

| Bagian | Informasi yang dicantumkan |
|:-------|:----------------------------|
| Ringkasan aplikasi | Masalah, pengguna utama, dan fungsi aplikasi |
| Prasyarat | Versi Flutter/Dart, perangkat atau target, dan akses layanan yang diperlukan |
| Instalasi dan konfigurasi | Perintah dependency dan konfigurasi yang aman; jangan mencantumkan secret |
| Cara menjalankan | Perintah yang benar-benar telah dicoba dan target pengujian |
| Alur penggunaan | Langkah penggunaan utama dengan tangkapan layar yang sesuai |
| Batasan | Fitur atau target yang belum didukung atau belum diuji |
| Pemecahan masalah | Gejala yang mungkin muncul dan langkah pemeriksaan |

Dokumentasikan hanya langkah yang benar-benar diperiksa. Jangan menyatakan aplikasi berjalan pada perangkat atau target yang belum diuji.

---

## 5. Memetakan Kebutuhan dan Keputusan Project

Pemetaan kebutuhan menunjukkan bagian aplikasi yang memenuhi kebutuhan pengguna. Buat satu baris untuk setiap kebutuhan utama agar pembaca dapat memeriksa hubungan antara dokumen kebutuhan, implementasi, dan pengujian.

| Kebutuhan | Fitur atau halaman | Status | Bukti atau catatan |
|:----------|:------------------|:-------|:-------------------|
| Pengguna dapat melihat daftar pengajuan | Halaman daftar | Selesai / sebagian / belum | Tangkapan layar atau nomor test case |
| Pengguna dapat menyimpan pengajuan | Form pengajuan | Selesai / sebagian / belum | Test case penyimpanan |
| Status pengajuan dapat dipantau | Label status dan detail | Selesai / sebagian / belum | Test case perubahan status |

Sertakan diagram arsitektur sederhana yang mencerminkan kode project. Contoh berikut hanya digunakan jika sesuai dengan implementasi Anda:

```mermaid
flowchart TB
  UI[Halaman dan widget] --> STATE[State halaman]
  STATE --> SERVICE[Service atau repository]
  SERVICE --> API[REST API]
  SERVICE --> LOCAL[Penyimpanan lokal]
```

Jelaskan keputusan teknis utama menggunakan pola **kebutuhan → keputusan → alasan → konsekuensi**. Contohnya, bila data perlu digunakan beberapa pengguna, jelaskan alasan penggunaan REST API dan konsekuensi ketergantungan pada jaringan. Jangan mencantumkan komponen arsitektur yang tidak ada pada kode project.

---

## 6. Menyusun Catatan Pengujian

Catatan pengujian menjelaskan apa yang diperiksa dan apa hasil aktualnya. Catatan ini membuat klaim tentang fitur dapat dinilai dari bukti, bukan hanya dari pernyataan penulis.

| ID | Fitur atau kebutuhan | Langkah pengujian | Hasil yang diharapkan | Hasil aktual | Status | Bukti |
|:---|:--------------------|:-----------------|:---------------------|:-------------|:------:|:------|
| TC-01 | Menampilkan daftar | Buka halaman daftar | Data tampil sesuai sumbernya | Isi berdasarkan hasil uji | Lulus / gagal / belum diuji | `bukti-pengujian/` |
| TC-02 | Validasi form | Kirim form tanpa mengisi field wajib | Pesan validasi tampil dan data tidak tersimpan | Isi berdasarkan hasil uji | Lulus / gagal / belum diuji | `bukti-pengujian/` |

Uji alur utama serta setidaknya satu keadaan yang tidak berhasil, seperti masukan tidak valid, daftar kosong, atau layanan tidak tersedia jika kondisi tersebut relevan. Jangan mengarang hasil; bila pengujian belum dilakukan, tuliskan statusnya sebagai belum diuji.

Simpan bukti yang mendukung catatan, misalnya tangkapan layar, keluaran test, atau log yang telah menghapus token dan data pribadi. Tangkapan layar tidak menggantikan catatan langkah dan hasil pengujian.

---

## 7. Menyusun Daftar Tindak Lanjut

Catat temuan dari pengujian, pemeriksaan kode, dan peninjauan dokumentasi. Prioritas membantu Anda memilih perbaikan yang paling berpengaruh sebelum project akhir dikumpulkan.

| Prioritas | Makna | Tindakan |
|:----------|:------|:---------|
| Tinggi | Alur utama tidak dapat digunakan, data tidak konsisten, atau ada risiko keamanan | Perbaiki sebelum UAS |
| Sedang | Fitur berjalan tetapi membingungkan atau belum menangani kondisi umum | Jadwalkan perbaikan sebelum finalisasi |
| Rendah | Penyempurnaan tampilan atau dokumentasi yang tidak menghambat alur utama | Catat sebagai perbaikan lanjutan |

Gunakan tabel berikut untuk menghubungkan setiap temuan dengan bukti dan rencana tindakan:

| No. | Temuan dan bukti | Prioritas | Tindakan perbaikan | Status |
|:---:|:-----------------|:---------|:------------------|:------:|
| 1 | | Tinggi / sedang / rendah | | Belum / proses / selesai |
| 2 | | Tinggi / sedang / rendah | | Belum / proses / selesai |

## 8. Pemeriksaan Mandiri Project

Sebelum mengumpulkan tugas, lakukan pemeriksaan mandiri terhadap kebutuhan, implementasi, dan dokumentasi:

- [ ] Setiap kebutuhan utama telah dipetakan ke fitur atau halaman.
- [ ] README atau dokumentasi menyebutkan prasyarat dan cara menjalankan aplikasi.
- [ ] Catatan pengujian mencantumkan langkah, hasil yang diharapkan, hasil aktual, dan status.
- [ ] Bukti pengujian sesuai dengan project dan tidak memuat data sensitif.
- [ ] Temuan yang belum diperbaiki dicatat sebagai batasan atau tindak lanjut.
- [ ] Keputusan teknis dijelaskan berdasarkan kebutuhan project.

---

## 9. Case Based Learning: Bukti Pengujian Belum Lengkap

Seorang mahasiswa melaporkan bahwa fitur pengajuan ruang sudah selesai. Namun, catatan pengujian hanya berisi pernyataan "fitur berhasil" tanpa langkah pengujian, hasil yang diharapkan, atau bukti. README juga belum menjelaskan cara menyiapkan data uji. Dari berkas yang tersedia, pembaca belum dapat memastikan kondisi apa yang sudah diperiksa.

Tugas analisis:

1. tentukan informasi yang perlu ditambahkan pada catatan pengujian;
2. susun satu test case untuk alur pengajuan berhasil dan satu untuk masukan tidak valid;
3. tentukan bukti yang sesuai untuk masing-masing test case;
4. tulis langkah menyiapkan data uji pada dokumentasi penggunaan;
5. catat risiko atau batasan yang belum dapat diuji.

Keluaran analisis:

- dua test case yang dapat diulang;
- daftar bukti pengujian yang diperlukan;
- satu catatan tindak lanjut yang merujuk hasil pemeriksaan.

Gunakan hasil analisis ini sebagai latihan untuk Tugas 15. Keluaran ini tidak perlu dikumpulkan sebagai berkas terpisah.

---

## 10. Aktivitas Kelompok — Tidak Diberlakukan

Aktivitas kelompok tidak diberlakukan pada Pertemuan 15 karena Tugas 15 dikumpulkan dan dinilai secara individu. Setiap mahasiswa menggunakan project yang sedang dikerjakan, mencatat hasil pemeriksaan sendiri, dan mengunggah dokumentasi serta bukti ke branch NIM masing-masing. Dengan cara ini, bukti penilaian dapat dikaitkan dengan hasil kerja setiap mahasiswa.

---

## 11. Latihan Individu

1. Pilih satu kebutuhan utama pada project Anda dan tentukan fitur yang memenuhinya.
2. Susun test case untuk alur berhasil dan satu kondisi gagal yang relevan.
3. Jalankan test case, lalu catat hasil aktual tanpa mengubahnya agar tampak berhasil.
4. Periksa apakah orang lain dapat memasang dependency dan menjalankan aplikasi dengan mengikuti README.
5. Catat kekurangan dokumentasi, hasil pengujian, atau implementasi sebagai tindak lanjut.
6. Susun prioritas perbaikan berdasarkan dampaknya terhadap alur utama dan pengguna.

---

## 12. Pemanfaatan AI sebagai Coding Assistant

**AI assistant (GitHub Copilot, ChatGPT, Claude, Gemini, Cursor) dapat digunakan sebagai alat bantu pembelajaran dengan ketentuan berikut:**

**✅ Gunakan AI untuk:**

- Memeriksa kejelasan dokumentasi penggunaan dan struktur laporan.
- Membantu menyusun skenario pengujian yang dapat Anda periksa sendiri.
- Memeriksa kelengkapan dokumentasi berdasarkan struktur yang ditetapkan.
- Membantu mengelompokkan temuan pengujian menjadi daftar tindak lanjut.

**❌ Jangan gunakan AI untuk:**

- Mengarang hasil pengujian atau tangkapan layar.
- Membuat penjelasan arsitektur yang tidak sesuai kode project.
- Memasukkan token, kredensial, atau data pribadi ke dalam prompt.

**Etika di kelas ini:**

1. Anda **wajib memahami dan memeriksa sendiri** isi dokumentasi, keputusan desain, dan hasil pengujian yang dikumpulkan.
2. Jika memakai AI, **cantumkan** pada refleksi tugas:

   ```text
   Deklarasi penggunaan AI: Claude — membantu menyusun draf skenario pengujian;
   skenario dijalankan dan hasilnya dicatat oleh penulis.
   ```

3. AI digunakan sebagai **asisten pembelajaran**, bukan sebagai **pengganti pemahaman project**. Anda tetap bertanggung jawab atas dokumentasi dan keakuratan hasil pengujian.

---

## 13. Kuis Formatif — Tidak Diberlakukan

Kuis terpisah tidak diberikan pada Pertemuan 15 karena capaian pertemuan ini dinilai melalui Tugas 15: dokumentasi project, catatan pengujian, dan daftar tindak lanjut. Komponen tersebut memberikan bukti langsung bahwa mahasiswa mampu memeriksa serta menjelaskan project yang dikembangkan.

---

## 14. Keluaran Pembelajaran — Tugas 15

**Tugas 15 — Dokumentasi dan Pengujian Project** (dikerjakan dan dikumpulkan secara individu).

Gunakan [Panduan Pengerjaan Tugas 15](./contoh-tugas-15-mahasiswa.md) sebagai daftar periksa pengumpulan. Dokumen itu berisi kerangka dan kriteria tugas, bukan contoh jawaban.

Gunakan project yang sama dengan Tugas 1–14. Kumpulkan berkas berikut:

1. `dokumentasi-penggunaan.md` — petunjuk prasyarat, instalasi, konfigurasi, dan menjalankan aplikasi;
2. `pemetaan-kebutuhan.md` — kebutuhan utama, fitur atau halaman terkait, status, dan alasan keputusan teknis;
3. `catatan-pengujian.md` — test case, hasil yang diharapkan, hasil aktual, status, dan bukti;
4. `bukti-pengujian/` — tangkapan layar atau keluaran test yang mendukung catatan;
5. `tindak-lanjut.md` — temuan yang belum selesai, prioritas, dan rencana perbaikan sebelum UAS;
6. `refleksi.md` — refleksi tiga kalimat tentang hasil pemeriksaan dan hal yang perlu diperbaiki;
7. deklarasi penggunaan AI pada `README.md` atau `refleksi.md`, jika AI digunakan.

**Cara Pengumpulan — Push ke Repository GitHub Kelas**

| Kelas | Repository | Folder |
|:------|:-----------|:-------|
| SI-VIIB | [SI-VIIB-Mobile](https://github.com/PBWFEND/SI-VIIB-Mobile) | `tugas-15/` |
| SI-VIIA | [SI-VIIA-Mobile](https://github.com/PBWFEND/SI-VIIA-Mobile) | `tugas-15/` |

**SI-VIIB:**
```bash
git clone https://github.com/PBWFEND/SI-VIIB-Mobile.git
cd SI-VIIB-Mobile
git checkout <nim>
```

**SI-VIIA:**
```bash
git clone https://github.com/PBWFEND/SI-VIIA-Mobile.git
cd SI-VIIA-Mobile
git checkout <nim>
```

1. Pastikan berada pada branch `<nim>`, lalu buat folder `tugas-15/`.
2. Simpan seluruh berkas Tugas 15 di folder tersebut. Jangan menyertakan skrip demo, materi presentasi, atau formulir peer review karena kegiatan tersebut tidak menjadi bagian tugas.
3. Pastikan dokumentasi dan bukti pengujian dapat dibuka serta tidak memuat kredensial atau data pribadi.
4. Commit dan push:

   ```bash
   git add tugas-15
  git commit -m "tugas-15: dokumentasi dan pengujian - <nama> <nim>"
   git push origin <nim>
   ```

5. Buat Pull Request ke `main`:

   ```bash
  gh pr create --base main --head <nim> --title "Tugas 15: Dokumentasi dan Pengujian - <nama> <nim>" --body "Pengumpulan dokumentasi project, catatan pengujian, dan tindak lanjut."
   ```

   Jika GitHub CLI tidak tersedia, gunakan **Compare & pull request** dengan `base: main` dan `compare: <nim>`.

6. Pastikan Pull Request dan seluruh berkas tugas dapat dibaca sebelum tenggat.

---

## 15. Rubrik Tugas 15

| Kriteria | Bobot | 4 (Sangat Baik) | 3 (Baik) | 2 (Cukup) | 1 (Perlu Bimbingan) |
|:---------|:-----:|:----------------|:---------|:----------|:--------------------|
| Dokumentasi penggunaan | 25% | Prasyarat, instalasi, konfigurasi, dan langkah penggunaan lengkap serta dapat diikuti | Dokumentasi cukup lengkap dengan beberapa langkah yang kurang jelas | Beberapa bagian penting tidak tersedia | Dokumentasi tidak tersedia atau tidak dapat diikuti |
| Pemetaan kebutuhan dan arsitektur | 20% | Setiap kebutuhan dipetakan ke fitur/halaman; arsitektur dijelaskan melalui diagram atau uraian yang sesuai; keputusan teknis beralasan | Sebagian besar kebutuhan dan keputusan dijelaskan dengan benar | Pemetaan atau penjelasan arsitektur terbatas | Tidak ada pemetaan atau uraian tidak sesuai project |
| Catatan pengujian dan bukti | 25% | Test case dapat diulang; hasil harapan dan aktual dicatat; bukti sesuai | Pengujian utama dicatat dengan kekurangan kecil pada bukti | Catatan hanya mencakup sebagian fitur atau hasil tidak jelas | Tidak ada catatan atau bukti pengujian |
| Tindak lanjut dan refleksi | 20% | Temuan diprioritaskan dengan tindakan jelas; refleksi mengacu hasil pemeriksaan | Tindak lanjut dan refleksi tersedia tetapi kurang terperinci | Tindak lanjut atau refleksi bersifat umum | Tidak ada tindak lanjut dan refleksi |
| Pengumpulan dan deklarasi AI | 10% | Berkas lengkap pada branch NIM dan Pull Request; deklarasi AI dicantumkan bila digunakan | Berkas utama terkumpul dengan kekurangan kecil | Berkas tidak lengkap atau deklarasi yang diwajibkan tidak ada | Tidak dikumpulkan melalui repository kelas |

**Nilai = Σ(bobot × skor) / 4.** Pengumpulan terlambat: pengurangan 1 level rubrik per hari.

---

## 16. Verifikasi Project dan Berkas Tugas

Jalankan pemeriksaan pada folder project. Gunakan target yang tersedia dan catat hasil aktualnya:

```bash
flutter pub get
flutter analyze
flutter test
flutter run -d chrome
```

Jika project tidak memiliki test, jelaskan bahwa `flutter test` belum tersedia atau belum dijalankan. Untuk project yang diuji pada perangkat lain, catat target dan perintah yang digunakan.

Periksa hasilnya:

- [ ] `flutter analyze` tidak menghasilkan error baru.
- [ ] Test yang tersedia dijalankan dan hasilnya dicatat.
- [ ] Alur utama diuji pada target yang dicantumkan dalam dokumentasi.
- [ ] Keadaan berhasil dan kondisi gagal yang relevan diperiksa.
- [ ] Catatan pengujian memiliki bukti yang sesuai.
- [ ] Bukti tidak memuat token, kredensial, atau data pribadi.

Periksa kelengkapan dokumen:

| No. | Pemeriksaan | Bukti |
|:---:|:------------|:------|
| 1 | Prasyarat dan langkah menjalankan project tercatat | README atau dokumentasi penggunaan |
| 2 | Kebutuhan utama dihubungkan dengan fitur atau halaman | `pemetaan-kebutuhan.md` |
| 3 | Skenario, hasil harapan, dan hasil aktual dicatat | `catatan-pengujian.md` |
| 4 | Tindak lanjut mencantumkan prioritas dan tindakan | `tindak-lanjut.md` |
| 5 | Refleksi dan deklarasi AI tersedia bila relevan | `refleksi.md` atau README |

---

## 17. Persiapan ke Pertemuan 16

Pertemuan 16 adalah UAS untuk finalisasi dan pengumpulan project individu ke repository kelas. Hasil pengujian dan daftar tindak lanjut dari Tugas 15 dapat digunakan untuk menentukan perbaikan sebelum pengumpulan akhir.

Persiapkan hal berikut:

- tindak lanjut berdasarkan hasil pengujian Tugas 15;
- project final dan kode sumber yang dapat dijalankan sesuai petunjuk;
- dokumentasi dan laporan yang memetakan kebutuhan ke implementasi;
- bukti pengujian serta batasan project;
- refleksi ketercapaian CPMK dan manfaat solusi bagi pengguna.

## Referensi Terkait

- [Flutter — Build and release](https://docs.flutter.dev/deployment) — panduan membangun aplikasi untuk target yang didukung.
- [Flutter — Architectural overview](https://docs.flutter.dev/resources/architectural-overview) — hubungan widget, state, dan lapisan aplikasi.
- [GitHub Docs — About READMEs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes) — struktur README yang memudahkan orang lain memahami repository.
- [Make a README](https://www.makeareadme.com/) — contoh bagian README untuk instalasi, penggunaan, dan batasan.
- [Nielsen Norman Group — Usability testing](https://www.nngroup.com/articles/usability-testing-101/) — pengamatan pengguna saat menjalankan tugas.
- [Semantic Versioning](https://semver.org/) — penomoran versi aplikasi.

---

### Lampiran: Template dan Berkas Pendukung

> Pertemuan ini tidak menghasilkan kode praktikum baru. Lampiran berisi template dokumentasi, catatan pengujian, dan panduan tugas.

| Berkas | Keterangan |
|:-------|:-----------|
| [`template-dokumentasi-penggunaan.md`](./template-dokumentasi-penggunaan.md) | Kerangka dokumentasi prasyarat, cara menjalankan, alur penggunaan, batasan, dan pemecahan masalah |
| [`template-catatan-pengujian.md`](./template-catatan-pengujian.md) | Kerangka test case, hasil yang diharapkan, hasil aktual, dan bukti pengujian |
| [`contoh-tugas-15-mahasiswa.md`](./contoh-tugas-15-mahasiswa.md) | Panduan pengerjaan Tugas 15 dan daftar periksa pengumpulan |
