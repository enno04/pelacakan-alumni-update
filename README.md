# Sistem Pelacakan Alumni (Prototipe Dashboard Pengumpulan Data)

Proyek ini adalah prototipe aplikasi web statis (HTML/JS) untuk mengumpulkan dan melacak rekam jejak alumni. Sistem ini dikembangkan untuk memenuhi kebutuhan "Daily Project" mata kuliah Rekayasa Kebutuhan. 

Pengembangan saat ini berfokus pada antarmuka (*frontend*) yang membuktikan bahwa sistem mampu mengakomodasi 8 parameter data alumni (termasuk sosial media, informasi pekerjaan, dan kontak) serta dilengkapi dengan sistem keamanan dasar berupa simulasi halaman *login*.

## Tautan Proyek
- **Source Code (GitHub):** https://github.com/enno04/pelacakan-alumni-update.git
- **Web Publish (Live Demo):** https://enno04.github.io/pelacakan-alumni-update/

## Akses Sistem (Login)
Untuk mengakses tabel data alumni, silakan gunakan kredensial berikut:
- **Username:** `Enno`
- **Password:** `rekayasakebutuhan`

*(Catatan: Sebagian data pekerjaan dan kontak alumni menggunakan data dummy untuk kepentingan pembelajaran sesuai instruksi tugas).*

---

## Tabel Pengujian Kualitas Aplikasi
Pengujian dilakukan berdasarkan rancangan spesifikasi kualitas perangkat lunak (Kesesuaian Fungsional, Usability, dan Performance).

| No | Aspek Kualitas | Skenario Pengujian / Test Case | Hasil yang Diharapkan | Hasil Pengujian | Status |
|---|---|---|---|---|---|
| 1 | **Functional Suitability** | Melakukan *login* dengan kredensial yang benar (`enno` / `rekayasakebutuhan`) | Sistem menyembunyikan form *login* dan menampilkan *dashboard* tabel data alumni. | Sistem berhasil mengarahkan pengguna ke *dashboard* tabel. | **PASS** |
| 2 | **Functional Suitability** | Melakukan *login* dengan kredensial yang salah | Sistem menahan pengguna di halaman *login* dan memunculkan peringatan "Username atau Password salah!". | Pesan peringatan (*error*) berhasil muncul. | **PASS** |
| 3 | **Usability** | Mengakses tabel data melalui layar sempit/perangkat *mobile* | Tabel tidak merusak tata letak keseluruhan (*overflow-x: auto* diterapkan) sehingga pengguna bisa men-*scroll* tabel ke samping dengan nyaman. | Tampilan responsif, komponen *card* dan *navbar* menyesuaikan layar. | **PASS** |
| 4 | **Performance Efficiency** | Memuat halaman awal website | Halaman dimuat dalam waktu kurang dari 2 detik tanpa hambatan (*render-blocking*). | Halaman langsung termuat sempurna berkat penggunaan DOM yang ringan dan CDN Bootstrap. | **PASS** |
| 5 | **Functional Suitability** | Menekan tombol "Logout" pada menu *navbar* | Sistem kembali menyembunyikan *dashboard* dan menampilkan form *login* kosong. | Berhasil kembali ke halaman utama (*login*). | **PASS** |
