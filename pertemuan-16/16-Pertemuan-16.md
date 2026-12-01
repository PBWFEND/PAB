# Pertemuan 16 — UAS: Finalisasi dan Pengumpulan Project Individu

| | |
|:--|:--|
| **Minggu** | 16 |
| **Tanggal** | Rabu, 30 Desember 2026 (SI-VIIB) / Sabtu, 2 Januari 2027 (SI-VIIA) |
| **CPMK** | CPMK-5 |
| **Model Pembelajaran** | Project Based Learning / UAS |
| **Stack** | Flutter + Dart, dokumentasi laporan |
| **Milestone** | M10 — UAS: Final Release |

> **Catatan penting:** Pertemuan 16 adalah sesi UAS untuk pengumpulan dan penilaian project akhir **secara individu** melalui repositori GitHub kelas. Penilaian didasarkan pada aplikasi, kode sumber, laporan, dokumentasi, dan bukti pengujian yang dikumpulkan. Tidak ada presentasi atau demonstrasi langsung pada UAS.
>
> **Batas cakupan:** Pertemuan ini tidak menambah fitur baru. Fokusnya adalah menyelesaikan project, memeriksa hasil implementasi dan pengujian, menyiapkan laporan, lalu mengirimkan seluruh berkas ke repositori kelas. Implementasi dan masukan dari pertemuan sebelumnya menjadi dasar finalisasi.

---

- [Pertemuan 16 — UAS: Finalisasi dan Pengumpulan Project Individu](#pertemuan-16--uas-finalisasi-dan-pengumpulan-project-individu)
  - [Daftar Isi](#daftar-isi)
  - [1. Keterkaitan Pertemuan dengan RPS OBE](#1-keterkaitan-pertemuan-dengan-rps-obe)
  - [2. Capaian Pembelajaran Pertemuan](#2-capaian-pembelajaran-pertemuan)
  - [3. Pemantik Kasus: Final App Belum Lengkap](#3-pemantik-kasus-final-app-belum-lengkap)
  - [4. Menyusun Laporan Akhir](#4-menyusun-laporan-akhir)
  - [5. Finalisasi Project Individu](#5-finalisasi-project-individu)
  - [6. Menyiapkan Berkas Project Individu](#6-menyiapkan-berkas-project-individu)
  - [7. Penilaian Berdasarkan Berkas Repository](#7-penilaian-berdasarkan-berkas-repository)
  - [8. Evaluasi Ketercapaian CPMK-5](#8-evaluasi-ketercapaian-cpmk-5)
  - [9. Case Based Learning: Finalisasi yang Terhenti](#9-case-based-learning-finalisasi-yang-terhenti)
  - [12. Pemanfaatan AI sebagai Coding Assistant](#12-pemanfaatan-ai-sebagai-coding-assistant)
  - [14. Keluaran Pembelajaran — Tugas 16](#14-keluaran-pembelajaran--tugas-16)
  - [15. Rubrik Tugas 16](#15-rubrik-tugas-16)
  - [16. Verifikasi Akhir Program](#16-verifikasi-akhir-program)
  - [17. Penutupan: Kesesuaian dengan Milestone M10](#17-penutupan-kesesuaian-dengan-milestone-m10)
  - [Referensi Terkait](#referensi-terkait)
   - [24. Refleksi Akhir dan Arah Lanjutan](#24-refleksi-akhir-dan-arah-lanjutan)
  - [Lampiran: Template dan Berkas Pendukung](#lampiran-template-dan-berkas-pendukung)

---

## 1. Keterkaitan Pertemuan dengan RPS OBE

Pertemuan 16 mendukung **CPMK-5**:

> Mahasiswa mampu menghasilkan, mendemonstrasikan, dan mempertanggungjawabkan solusi mobile untuk kebutuhan Sistem Informasi.

Pada RPS, pertemuan ini dikaitkan dengan **Sub-CPMK-5.2**, yaitu mahasiswa mampu mendemonstrasikan dan mempertanggungjawabkan solusi aplikasi bergerak. Untuk UAS ini, mahasiswa menunjukkan ketercapaian melalui aplikasi final, kode sumber, laporan, dokumentasi, dan bukti pengujian yang dikumpulkan secara individu. Tidak ada presentasi atau demonstrasi langsung.

Pertemuan 15 telah menghasilkan dokumentasi dan masukan perbaikan. Pada Pertemuan 16, setiap mahasiswa memfinalisasi project dan mengumpulkan berkas penilaian ke repositori kelas.

Keterkaitan dengan milestone:

| Milestone | Deliverable yang diselesaikan |
|:----------|:------------------------------|
| M8 — Candidate Release | Aplikasi terintegrasi dan build yang dapat dijalankan |
| M9 — Dokumentasi dan Evaluasi Project | Dokumentasi penggunaan, pemetaan kebutuhan, catatan pengujian, dan tindak lanjut |
| M10 — UAS: Final Release | Project individu pada repositori kelas, laporan, dokumentasi, dan bukti pengujian |

```mermaid
timeline
   title Posisi Pertemuan 16 dalam Peta 16 Minggu
   section Integrasi Project
      Minggu 14 : Integrasi fitur dan penyempurnaan UI/UX : Candidate release
   section Dokumentasi dan Pengujian
      Minggu 15 : Dokumentasi penggunaan dan pengujian : Daftar tindak lanjut
   section UAS
      Minggu 16 : Finalisasi project individu : Pengumpulan ke repository kelas (pertemuan ini)
```

---

## 2. Capaian Pembelajaran Pertemuan

Setelah mengikuti pertemuan ini, mahasiswa mampu:

| No. | Kemampuan | Indikator |
|:---:|:----------|:----------|
| 1 | Memfinalisasi project individu | Fitur sesuai kebutuhan telah diterapkan dan versi final dicatat pada repository |
| 2 | Menyusun laporan akhir | Laporan memetakan setiap kebutuhan ke fitur atau halaman yang diimplementasikan serta memuat bukti pengujian dan batasan |
| 3 | Memeriksa kualitas project | Kode sumber, petunjuk penggunaan, dan hasil pemeriksaan tersedia pada berkas yang dikumpulkan |
| 4 | Mengumpulkan project ke repositori kelas | Seluruh berkas wajib berada pada folder individu dengan struktur yang ditentukan |
| 5 | Mengevaluasi hasil pengembangan | Refleksi dan penilaian ketercapaian CPMK-5 ditulis berdasarkan hasil project |

---

## 3. Pemantik Kasus: Final App Belum Lengkap

Versi kandidat aplikasi telah disiapkan pada Pertemuan 14 dan menerima masukan pada Pertemuan 15. Pada UAS, setiap mahasiswa mengumpulkan project final secara individu. Berkas yang dikumpulkan perlu menunjukkan hasil pengembangan secara jelas:

- laporan akhir belum menunjukkan fitur atau halaman yang memenuhi setiap kebutuhan serta belum menyertakan bukti pengujian;
- sebagian masukan belum diterapkan atau belum disertai alasan jika tidak diterapkan;
- petunjuk menjalankan project atau berkas pendukung belum lengkap;
- refleksi dan evaluasi ketercapaian CPMK-5 belum ditulis.

Pertanyaan pemantik:

1. Apa perbedaan final release dengan candidate release?
2. Laporan akhir harus memuat bagian apa yang belum tercakup pada laporan pengembangan?
3. Berkas apa yang perlu disertakan agar project dapat diperiksa dan dijalankan dari repository?
4. Bukti apa yang dapat digunakan untuk menunjukkan bahwa fitur utama telah diuji?
5. Bagaimana laporan menjelaskan batasan project dan hasil evaluasi?

---

## 4. Menyusun Laporan Akhir

Gunakan struktur berikut saat menulis `laporan-project.md`. Struktur ini sama dengan bagian-bagian pada [template laporan project](./template-laporan-project.md).

| Bagian laporan | Isi yang perlu disertakan |
|:---------------|:-------------------------|
| 1. Judul | Nama aplikasi dan fungsi utamanya |
| 2. Pendahuluan | Masalah, pengguna, dan tujuan project |
| 3. Metodologi | Kebutuhan, prioritas, dan sumbernya; rancangan serta keputusan teknis; ringkasan implementasi |
| 4. Hasil | Pemetaan kebutuhan ke fitur/halaman; implementasi fitur; hasil pengujian beserta bukti |
| 5. Pembahasan | Perbandingan hasil aktual dengan harapan, kendala, dan perbaikan atau tindak lanjut |
| 6. Kesimpulan | Ketercapaian CPMK-5, batasan, refleksi, dan kontribusi individu |

Laporan akhir harus dapat dipertanggungjawabkan oleh penulis, bukan hanya berisi ringkasan.

---

## 5. Finalisasi Project Individu

Final app dikembangkan dari candidate release pada Pertemuan 14. Setiap mahasiswa menindaklanjuti masukan dari pertemuan sebelumnya dan memastikan hasil akhir sesuai kebutuhan project.

Tahapan finalisasi:

1. pilih perbaikan berdasarkan kebutuhan dan tingkat prioritas;
2. terapkan perbaikan pada kode sumber;
3. jalankan pemeriksaan yang relevan, seperti `flutter analyze` dan `flutter test` jika test tersedia;
4. uji kembali alur utama dan catat hasilnya;
5. catat versi final serta batasan yang masih ada.

---

## 6. Menyiapkan Berkas Project Individu

Kumpulkan project dalam satu folder individu pada repository kelas. Berkas berikut membantu dosen memeriksa fungsi aplikasi, keterkaitan fitur dengan kebutuhan, dan proses pengujian tanpa presentasi atau demonstrasi langsung:

| Bagian | Isi |
|:-------|:----|
| `final-app/` | Project Flutter lengkap: kode sumber, `pubspec.yaml`, aset yang diperlukan, dan konfigurasi project. Jangan sertakan folder hasil generasi seperti `build/` atau `.dart_tool/`. |
| `README.md` | Nama dan ringkasan project, cara instalasi dependency, cara menjalankan, fitur utama, versi, dan batasan yang diketahui. |
| `laporan-project.md` | Masalah, pengguna, kebutuhan, pemetaan kebutuhan ke fitur, keputusan implementasi, hasil pengujian, batasan, dan refleksi. |
| `bukti-pengujian/` | Test case dan hasilnya; sertakan tangkapan layar atau log yang mendukung klaim pengujian. |

Pastikan README menjelaskan target yang telah diuji dan perintah untuk menjalankan aplikasi. Bukti pengujian harus berasal dari project Anda dan sesuai dengan fitur yang dilaporkan.

---

## 7. Penilaian Berdasarkan Berkas Repository

Penilaian dilakukan terhadap berkas yang dikumpulkan pada repository kelas. Dosen memeriksa kesesuaian project dengan kebutuhan, kode sumber, dokumentasi, dan bukti pengujian. UAS tidak mencakup presentasi atau demonstrasi langsung.

Sebelum dikumpulkan, periksa bahwa:

- project dapat diambil dari repository dan petunjuk di README cukup untuk menjalankannya;
- setiap kebutuhan utama dipetakan ke fitur atau halaman yang relevan;
- hasil pengujian mencantumkan skenario, hasil yang diharapkan, dan hasil aktual;
- batasan project dijelaskan secara jujur;
- struktur folder dan nama berkas mengikuti panduan Tugas 16.

---

## 8. Evaluasi Ketercapaian CPMK-5

Evaluasi ketercapaian CPMK-5 dilakukan berdasarkan project dan dokumen yang dikumpulkan. Laporan memuat:

- hasil akhir pengembangan dan kesesuaiannya dengan kebutuhan;
- bukti pengujian fitur utama;
- manfaat solusi bagi pengguna dan batasan project;
- refleksi pembelajaran serta kontribusi individu.

---

## 9. Case Based Learning: Project Final dengan Bukti yang Belum Lengkap

Seorang mahasiswa telah menyelesaikan sebagian besar fitur, tetapi README belum menjelaskan cara menjalankan project dan laporan belum menyertakan hasil pengujian. Analisis kasus ini membantu Anda memeriksa apakah project individu dapat dinilai berdasarkan berkas yang dikumpulkan.

Tugas analisis:

1. identifikasi berkas dan informasi yang belum tersedia;
2. tentukan bukti yang diperlukan untuk memeriksa fitur utama;
3. susun urutan perbaikan sebelum pengumpulan;
4. jelaskan bagaimana kebutuhan dapat ditelusuri ke fitur dan hasil pengujian.

Keluaran analisis:

- daftar informasi yang perlu dilengkapi pada README dan laporan;
- pemetaan bukti pengujian yang diperlukan;
- urutan perbaikan project sebelum pengumpulan.

Gunakan hasil analisis ini untuk membantu menyusun laporan dan tindak lanjut pada Tugas 16. Hasil ini bukan berkas pengumpulan terpisah.


## 12. Pemanfaatan AI sebagai Coding Assistant

**AI assistant (GitHub Copilot, ChatGPT, Claude, Gemini, Cursor) dapat digunakan sebagai alat bantu pembelajaran dengan ketentuan berikut:**

**Gunakan AI untuk:**

- Memeriksa kelengkapan laporan dan struktur evaluasi.
- Meninjau kejelasan README dan laporan tanpa menambahkan fakta yang belum Anda verifikasi.

**Jangan gunakan AI untuk:**

- Mengarang hasil implementasi, pengujian, atau isi laporan.
- Menghasilkan seluruh project untuk dikumpulkan tanpa analisis dan pemahaman Anda.

**Etika di kelas ini:**

1. Anda **wajib memahami dan bertanggung jawab** atas kode, laporan, serta bukti pengujian yang dikumpulkan.
2. Jika memakai AI, **cantumkan** nama alat dan tujuan penggunaannya pada README atau laporan.
3. AI digunakan sebagai **asisten pembelajaran**, bukan sebagai **pengganti pemahaman project**.


## 14. Keluaran Pembelajaran — Tugas 16

**Tugas 16 — Project Akhir Individu** (dikumpulkan pada sesi UAS Pertemuan 16).

Gunakan [Panduan Pengerjaan Tugas 16](./contoh-tugas-16-mahasiswa.md) sebagai kerangka pengumpulan.

Gunakan project yang sama dengan Tugas 1–15. Setiap mahasiswa mengerjakan dan mengumpulkan project secara individu. Tidak ada presentasi atau demonstrasi langsung. Siapkan:

1. project Flutter final pada folder `final-app/`;
2. README berisi deskripsi, petunjuk menjalankan, fitur, versi, dan batasan;
3. laporan project sesuai [template laporan](./template-laporan-project.md);
4. bukti pengujian fitur utama;
5. refleksi dan deklarasi penggunaan AI, jika menggunakan AI.

### Cara Pengumpulan — Push ke Repository GitHub Kelas

Kirimkan seluruh berkas ke repository kelas masing-masing dengan workflow yang sama seperti Tugas 15: gunakan branch bernama NIM, simpan berkas pada folder `UAS-16/` di root repository, lalu buat Pull Request ke `main`. Folder tersebut berada pada branch pribadi setiap mahasiswa sehingga pengumpulan tetap dinilai secara individu.

| Kelas | Repository | Folder |
|:------|:-----------|:-------|
| SI-VIIB | [SI-VIIB-Mobile](https://github.com/PBWFEND/SI-VIIB-Mobile) | `UAS-16/` |
| SI-VIIA | [SI-VIIA-Mobile](https://github.com/PBWFEND/SI-VIIA-Mobile) | `UAS-16/` |

Clone repository kelas Anda, lalu checkout branch bernama NIM.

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

Langkah berikutnya:

1. Pastikan Anda berada pada branch `<nim>`, lalu buat folder `UAS-16/` di root repository.
2. Simpan `final-app/`, `README.md`, `laporan-project.md`, dan `bukti-pengujian/` di dalam folder tersebut.
3. Periksa kembali struktur berkas dan jalankan project mengikuti instruksi di README.
4. Commit dan push ke branch NIM:
   ```bash
   git add UAS-16
   git commit -m "tugas-16: project akhir - <nama> <nim>"
   git push origin <nim>
   ```
5. Buat Pull Request dari branch `<nim>` ke `main`:
   ```bash
   gh pr create --base main --head <nim> --title "Tugas 16: Project Akhir - <nama> <nim>" --body "Pengumpulan project akhir individu, laporan, dan bukti pengujian."
   ```
   Jika GitHub CLI tidak tersedia, pilih **Compare & pull request** dengan `base: main` dan `compare: <nim>`.
6. Pastikan Pull Request dan berkas pengumpulan dapat dibuka sebelum tenggat.

---

## 15. Rubrik Tugas 16

| Kriteria | Bobot | 4 (Sangat Baik) | 3 (Baik) | 2 (Cukup) | 1 (Perlu Bimbingan) |
|:---------|:-----:|:----------------|:---------|:----------|:--------------------|
| Implementasi project | 35% | Fitur utama berjalan dan sesuai kebutuhan; kode terstruktur dan project dapat dijalankan mengikuti README | Sebagian besar fitur utama berjalan; terdapat kekurangan kecil pada implementasi atau petunjuk | Hanya sebagian fitur berjalan atau project sulit dijalankan | Project tidak dapat dijalankan atau fitur utama tidak tersedia |
| Pemetaan kebutuhan | 20% | Setiap kebutuhan dipetakan ke fitur/halaman dan status implementasinya dijelaskan | Sebagian besar kebutuhan dipetakan dengan jelas | Pemetaan hanya mencakup sebagian kecil kebutuhan | Tidak ada pemetaan kebutuhan ke implementasi |
| Pengujian dan bukti | 20% | Skenario, hasil yang diharapkan, hasil aktual, dan bukti tersedia serta konsisten | Bukti tersedia untuk sebagian besar fitur utama | Bukti terbatas atau tidak cukup menjelaskan hasil | Tidak ada bukti pengujian |
| Laporan dan dokumentasi | 15% | Laporan dan README lengkap, akurat, serta menjelaskan cara menjalankan dan batasan project | Dokumen cukup lengkap dengan beberapa informasi yang belum jelas | Dokumen tidak lengkap atau petunjuk menjalankan tidak memadai | Laporan dan README tidak tersedia |
| Pengumpulan individu dan refleksi | 10% | Berkas lengkap pada folder individu; refleksi spesifik; deklarasi AI dicantumkan bila digunakan | Berkas utama terkumpul; refleksi atau deklarasi kurang lengkap | Berkas tidak lengkap atau refleksi sangat umum | Project tidak dikumpulkan pada folder individu |

**Nilai = Σ(bobot × skor) / 4.**

---

## 16. Verifikasi Akhir Program

Periksa berkas sebelum push ke repository kelas:

- [ ] Project Flutter lengkap berada pada `final-app/` dan tidak menyertakan hasil generasi seperti `build/` atau `.dart_tool/`.
- [ ] README memuat prasyarat, cara memasang dependency, cara menjalankan, fitur utama, versi, dan batasan.
- [ ] Laporan memetakan kebutuhan ke fitur, merangkum keputusan, serta mencantumkan hasil pengujian.
- [ ] Hasil `flutter analyze` dicatat; `flutter test` dijalankan dan hasilnya dicatat jika project memiliki test.
- [ ] Bukti pengujian sesuai dengan fitur yang dilaporkan.
- [ ] Refleksi dan deklarasi penggunaan AI dicantumkan jika relevan.
- [ ] Seluruh berkas berada di folder `UAS-16/` pada branch NIM dan telah di-push.
- [ ] Pull Request dari branch NIM ke `main` telah dibuat.

---

## 17. Penutupan: Kesesuaian dengan Milestone M10

Pertemuan 16 menutup proses pengembangan project pada milestone M10 — UAS: Final Release.

Project final individu, laporan, dokumentasi, dan bukti pengujian menjadi bukti pencapaian CPMK-5. Penilaian dilakukan dari berkas yang dikumpulkan pada repository kelas, tanpa presentasi atau demonstrasi langsung.

---

## Referensi Terkait

- [Flutter — Build and release](https://docs.flutter.dev/deployment) — kesiapan build web dan Android untuk rilis final.
- [Flutter — Architectural overview](https://docs.flutter.dev/resources/architectural-overview) — hubungan widget, state, dan lapisan aplikasi.
- [Semantic Versioning](https://semver.org/) — penomoran versi aplikasi final.

## 24. Refleksi Akhir dan Arah Lanjutan

Enam belas minggu perkuliahan membentuk tahapan pengembangan aplikasi bergerak yang saling berkaitan. Minggu 1–3 membangun dasar Flutter dan Dart. Minggu 4–6 menerapkan analisis kebutuhan, perancangan UI/UX, navigasi, dan interaksi. Minggu 7 mengelola data lokal, sedangkan Minggu 8 mengevaluasi pemahaman dan progress project. Minggu 9–11 mengembangkan integrasi REST API dan fitur perangkat. Minggu 12–13 berfokus pada validasi, keamanan, testing, dan perbaikan. Minggu 14–15 mengintegrasikan serta mendokumentasikan project, lalu Minggu 16 menutup proses melalui finalisasi dan pengumpulan project individu.

Kemampuan yang perlu dipertahankan setelah mata kuliah ini adalah kebiasaan menghubungkan kebutuhan pengguna dengan implementasi dan bukti pengujian. Saat memilih widget, struktur data, package, service, atau cara integrasi, pertimbangkan tiga hal: masalah apa yang diselesaikan, mengapa pilihan tersebut sesuai, dan apa konsekuensinya bagi pengguna serta pemeliharaan aplikasi. Refleksi akhir sebaiknya merujuk pada fitur, keputusan, hasil pengujian, dan batasan yang tercatat dalam project—bukan hanya kesan umum.

Arah lanjutan yang dapat dipelajari setelah mata kuliah ini antara lain:

1. Memperdalam pengujian Flutter, termasuk widget test dan integration test.
2. Mempelajari pengelolaan state dan arsitektur aplikasi yang lebih terstruktur sesuai kebutuhan project.
3. Mengembangkan dukungan penggunaan offline dan sinkronisasi data dengan REST API.
4. Memperkuat keamanan aplikasi, privasi data, serta pengelolaan permission perangkat.
5. Mempelajari proses build, distribusi aplikasi, dan otomatisasi pemeriksaan melalui CI/CD.


---

### Lampiran: Template dan Berkas Pendukung

> Pertemuan ini tidak menghasilkan kode praktikum baru. Lampiran berisi template laporan dan evaluasi.

| Berkas | Keterangan |
|:-------|:-----------|
| [`template-laporan-project.md`](./template-laporan-project.md) | Kerangka laporan akhir: kebutuhan, pemetaan kebutuhan ke implementasi, pengujian, batasan, dan refleksi |
| [`contoh-tugas-16-mahasiswa.md`](./contoh-tugas-16-mahasiswa.md) | Panduan pengerjaan project akhir individu dan daftar periksa pengumpulan |
