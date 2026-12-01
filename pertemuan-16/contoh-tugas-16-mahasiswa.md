# Panduan Pengerjaan Tugas 16 — Project Akhir Individu

Dokumen ini adalah panduan pengumpulan, bukan contoh jawaban. Gunakan project yang sama dengan Tugas 1–15. Project dikerjakan dan dikumpulkan secara individu melalui repository GitHub kelas. Tidak ada presentasi atau demonstrasi langsung pada UAS.

## 1. Berkas yang Dikumpulkan

```text
UAS-16/                            # pada branch bernama NIM
├── README.md
├── final-app/
├── laporan-project.md
└── bukti-pengujian/
```

## 2. Laporan Akhir

Susun laporan akhir menggunakan [template laporan project](./template-laporan-project.md).

| Bagian laporan | Isi yang perlu ditulis |
|:---------------|:-----------------------|
| 1. Judul | Nama aplikasi dan fungsi utamanya |
| 2. Pendahuluan | Masalah, pengguna, dan tujuan project |
| 3. Metodologi | Kebutuhan, prioritas, dan sumbernya; rancangan serta keputusan teknis; ringkasan implementasi |
| 4. Hasil | Pemetaan kebutuhan ke fitur/halaman; implementasi fitur; hasil pengujian beserta bukti |
| 5. Pembahasan | Perbandingan hasil aktual dengan harapan, kendala, serta perbaikan atau tindak lanjut |
| 6. Kesimpulan | Ketercapaian CPMK-5, batasan, refleksi, dan kontribusi individu |

## 3. Finalisasi Project

Finalisasi dilakukan berdasarkan masukan dan hasil pengujian project sebelumnya.

- [ ] Daftar perbaikan diterjemahkan menjadi perbaikan kode.
- [ ] Fitur utama diuji kembali.
- [ ] Versi final dicatat.
- [ ] Batasan project dijelaskan pada laporan.

## 4. README dan Bukti Pengujian

- [ ] README berisi deskripsi project, prasyarat, dependency, cara menjalankan, fitur, versi, dan batasan.
- [ ] Bukti pengujian menunjukkan skenario dan hasil aktual dari fitur utama.
- [ ] Hasil `flutter analyze` dicatat; `flutter test` dijalankan jika project memiliki test.

## 5. Pengumpulan ke Repository Kelas

| Kelas | Repository | Folder |
|:------|:-----------|:-------|
| SI-VIIB | [SI-VIIB-Mobile](https://github.com/PBWFEND/SI-VIIB-Mobile) | `UAS-16/` |
| SI-VIIA | [SI-VIIA-Mobile](https://github.com/PBWFEND/SI-VIIA-Mobile) | `UAS-16/` |

Ikuti alur pengumpulan yang sama seperti Tugas 15:

1. Clone repository kelas dan checkout branch bernama NIM.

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
2. Simpan seluruh berkas di folder `UAS-16/` pada root repository.
3. Commit dan push ke branch NIM:
	```bash
	git add UAS-16
	git commit -m "tugas-16: project akhir - <nama> <nim>"
	git push origin <nim>
	```
4. Buat Pull Request dari branch `<nim>` ke `main`. Jika GitHub CLI tersedia, jalankan:
	```bash
	gh pr create --base main --head <nim> --title "Tugas 16: Project Akhir - <nama> <nim>" --body "Pengumpulan project akhir individu, laporan, dan bukti pengujian."
	```
	Jika tidak, gunakan **Compare & pull request** dengan `base: main` dan `compare: <nim>`.
5. Pastikan Pull Request dan berkas di dalam folder `UAS-16/` dapat dibuka sebelum tenggat.

## 6. Refleksi dan Deklarasi AI

- [ ] Refleksi menjelaskan pembelajaran dan kontribusi Anda pada project.
- [ ] Deklarasi penggunaan AI dicantumkan jika AI digunakan.

## 7. Pemeriksaan Sebelum Pengumpulan

- [ ] Laporan akhir lengkap.
- [ ] Project dapat dijalankan sesuai petunjuk README.
- [ ] Kebutuhan utama dipetakan ke fitur dan bukti pengujian.
- [ ] Berkas tersimpan di folder `UAS-16/` pada branch NIM.
- [ ] Perubahan telah di-push ke branch NIM dan Pull Request ke `main` telah dibuat.
