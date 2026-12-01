# Template Laporan Project

Template ini membantu mahasiswa menyusun laporan project akhir individu untuk UAS. Isi setiap bagian berdasarkan project dan hasil pemeriksaan yang benar-benar dilakukan. Ganti teks di dalam tanda kurung siku dengan informasi project Anda. Contoh di bawah menunjukkan bentuk penulisan, bukan laporan lengkap.

## 1. Judul

Tuliskan nama aplikasi dan fungsi utamanya.

**Pola:** `[Nama aplikasi]: [fungsi utama untuk pengguna]`

**Contoh:** `RuangLab: Aplikasi Pengajuan Peminjaman Ruang Laboratorium`

## 2. Pendahuluan

Jelaskan masalah yang menjadi dasar project, siapa pengguna utamanya, dan tujuan aplikasi.

**Pola penulisan:**

> Project ini ditujukan bagi `[pengguna]` yang mengalami `[masalah]`. Aplikasi membantu pengguna untuk `[tujuan]` melalui fitur `[fitur utama]`.

**Contoh:** "Project ini ditujukan bagi mahasiswa yang perlu mengajukan peminjaman ruang laboratorium. Aplikasi membantu mahasiswa mengirim pengajuan dan memeriksa statusnya."

## 3. Metodologi

Uraikan bagaimana kebutuhan ditentukan, bagaimana rancangan dipilih, dan bagaimana project diimplementasikan.

### 3.1 Kebutuhan

Cantumkan kebutuhan utama, prioritasnya, dan sumber kebutuhan tersebut. Rujuk dokumen kebutuhan yang telah disusun sebelumnya.

### 3.2 Rancangan dan Keputusan Teknis

Jelaskan rancangan yang digunakan dan keputusan teknis utama beserta alasan serta konsekuensinya.

**Pola keputusan:** "Untuk memenuhi `[kebutuhan]`, saya memilih `[keputusan]` karena `[alasan]`. Konsekuensinya, `[dampak atau batasan]`."

### 3.3 Implementasi

Ringkas fitur atau komponen yang benar-benar dibuat dan hubungkan dengan kebutuhan yang dipenuhi.

## 4. Hasil

### Pemetaan Kebutuhan ke Implementasi

Hubungkan setiap kebutuhan utama dengan fitur atau halaman yang dibuat. Cantumkan status dan bukti yang dapat diperiksa.

| ID kebutuhan | Kebutuhan | Fitur atau halaman | Status | Bukti |
|:-------------|:----------|:------------------|:-------|:------|
| `F-01` | `[rumusan kebutuhan]` | `[fitur/halaman]` | `[selesai/sebagian/belum]` | `[ID test case atau lokasi bukti]` |

### Implementasi Fitur

Ringkas fitur yang selesai dan jelaskan hubungan fitur tersebut dengan kebutuhan. Hindari hanya menyalin daftar nama halaman.

### Hasil Pengujian

Catat skenario yang dijalankan, hasil yang diharapkan, hasil aktual, dan bukti. Tulis hasil yang benar-benar diamati; tandai pengujian yang belum dilakukan sebagai **belum diuji**.

| ID test | Skenario | Hasil yang diharapkan | Hasil aktual | Status | Bukti |
|:--------|:---------|:---------------------|:-------------|:------:|:------|
| `TC-01` | `[langkah atau kondisi yang diuji]` | `[hasil yang diharapkan]` | `[hasil pengamatan]` | `[lulus/gagal/belum diuji]` | `[nama berkas]` |

## 5. Pembahasan

Bahas apakah hasil aktual sesuai dengan hasil yang diharapkan. Jika terdapat perbedaan, jelaskan penyebab yang diketahui dan perbaikan yang dilakukan atau direncanakan.

**Pola penulisan:** "Pada `TC-[ID]`, hasil aktual `[hasil]` `[sesuai/tidak sesuai]` dengan harapan karena `[alasan berdasarkan pemeriksaan]`. Tindak lanjutnya adalah `[perbaikan atau rencana]`."

## 6. Kesimpulan

Rangkum hasil project dan bukti yang mendukung ketercapaian CPMK-5, lalu jelaskan batasan serta kontribusi Anda.

- **Ketercapaian CPMK:** hubungkan kemampuan menghasilkan dan mempertanggungjawabkan solusi dengan fitur, kode, dokumentasi, atau hasil pengujian yang diserahkan.
- **Batasan:** sebutkan fitur atau target yang belum didukung atau belum diuji.
- **Refleksi dan kontribusi individu:** jelaskan bagian yang Anda kerjakan, hal yang dipelajari, dan perbaikan yang akan diprioritaskan.

**Pola refleksi:** "Kontribusi saya mencakup `[bagian yang dikerjakan]`. Dari hasil pengujian, saya mengetahui bahwa `[temuan]`. Pengembangan berikutnya yang perlu diprioritaskan adalah `[arah perbaikan]` karena `[alasan]`."
