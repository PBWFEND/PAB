# Panduan Pengerjaan Tugas 15 — Dokumentasi dan Pengujian Project

Dokumen ini adalah panduan pengerjaan, bukan contoh jawaban. Gunakan project yang sama dengan Tugas 1–14. Tugas dikerjakan dan dikumpulkan secara individu melalui repository kelas. Tidak ada presentasi atau demonstrasi langsung.

## 1. Berkas yang Dikumpulkan

```text
tugas-15/
├── README.md
├── dokumentasi-penggunaan.md
├── pemetaan-kebutuhan.md
├── catatan-pengujian.md
├── bukti-pengujian/
├── tindak-lanjut.md
└── refleksi.md
```

Simpan bukti berupa tangkapan layar atau keluaran test pada `bukti-pengujian/`. Jangan menyimpan token, kredensial, atau data pribadi.

Gunakan `README.md` untuk mencantumkan identitas project, daftar berkas tugas, dan deklarasi penggunaan AI jika digunakan.

## 2. Dokumentasi Penggunaan

Susun dokumentasi menggunakan [template dokumentasi penggunaan](./template-dokumentasi-penggunaan.md). Dokumentasi harus dapat diikuti orang lain tanpa penjelasan lisan.

| No. | Pemeriksaan | Status | Bukti |
|:---:|:------------|:------:|:------|
| 1 | Prasyarat dan versi tercatat | | |
| 2 | Perintah instalasi dan menjalankan diuji | | |
| 3 | Konfigurasi atau data uji dijelaskan tanpa membagikan kredensial asli | | |
| 4 | Alur utama memiliki tangkapan layar | | |
| 5 | Batasan pengujian ditulis | | |
| 6 | Pemecahan masalah memuat gejala umum | | |

## 3. Pemetaan Kebutuhan — `pemetaan-kebutuhan.md`

Hubungkan kebutuhan utama dari dokumen kebutuhan dengan bagian project yang memenuhinya. Sertakan diagram arsitektur sederhana bila sesuai dengan implementasi.

| Kebutuhan | Fitur atau halaman | Status | Alasan atau catatan |
|:----------|:------------------|:-------|:-------------------|
| | | Selesai / sebagian / belum | |

Jelaskan sedikitnya dua keputusan teknis dengan pola kebutuhan, keputusan, alasan, dan konsekuensi. Uraian harus sesuai dengan kode yang dikumpulkan.

## 4. Catatan Pengujian — `catatan-pengujian.md`

Gunakan [template catatan pengujian](./template-catatan-pengujian.md). Uji alur utama dan setidaknya satu kondisi gagal yang relevan.

Untuk setiap skenario, tuliskan langkah, hasil yang diharapkan, hasil aktual, status, dan lokasi bukti. Jika pengujian belum dilakukan, tandai sebagai belum diuji; jangan mengarang hasil.

## 5. Bukti Pengujian — `bukti-pengujian/`

Sertakan tangkapan layar, keluaran test, atau log yang mendukung catatan pengujian. Pastikan bukti berasal dari aplikasi yang dijalankan dan tidak memuat token, kredensial, atau data pribadi.

## 6. Tindak Lanjut — `tindak-lanjut.md`

Catat temuan yang belum selesai dan susun tindakan berdasarkan dampaknya terhadap alur utama.

| No. | Temuan dan bukti | Prioritas | Tindakan perbaikan | Status |
|:---:|:-----------------|:---------|:------------------|:------:|
| 1 | | Tinggi / sedang / rendah | | Belum / proses / selesai |
| 2 | | Tinggi / sedang / rendah | | Belum / proses / selesai |

## 7. Refleksi — `refleksi.md`

Tulis refleksi tiga kalimat yang memuat:

1. hasil pengujian yang paling penting dan alasannya;
2. batasan atau masalah yang masih perlu diperbaiki;
3. tindakan utama yang akan dilakukan sebelum UAS.

Cantumkan deklarasi penggunaan AI bila digunakan, misalnya:

```text
Deklarasi penggunaan AI: Claude — membantu menyusun draf skenario pengujian;
skenario dijalankan dan hasilnya dicatat oleh penulis.
```

## 8. Pemeriksaan Sebelum Pull Request

- [ ] Branch aktif menggunakan NIM mahasiswa.
- [ ] Folder tugas bernama `tugas-15/`.
- [ ] Dokumentasi dapat diikuti orang lain.
- [ ] Kebutuhan utama dipetakan ke fitur atau halaman.
- [ ] Catatan pengujian memuat langkah, hasil harapan, hasil aktual, dan bukti.
- [ ] Bukti berasal dari project yang dijalankan dan tidak memuat data sensitif.
- [ ] Tindak lanjut dan refleksi tersedia.
- [ ] Refleksi dan deklarasi AI tersedia.
- [ ] Pull Request dibuat ke `main`.
