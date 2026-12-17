# Bukti pengerjaan dan demo: Cross-Task Active Learning for Indoor Mobile Robot Domain Adaptation

Repositori ini berisi bukti pengerjaan dan demo penelitian IJCCS #125036 (Cross-Task Active Learning for Indoor Mobile Robot Domain Adaptation). Ini bukan repositori kode penelitian. Kode pelatihan, pipeline active learning, dan dataset tidak ada di sini.

## Struktur

- `video/`: tiga video demo (tabel di bawah).
- `data_kecil/`: catatan peneliti yang tampil di video naratif, dan nilai yang digambar di animasi hasil eksperimen.
- `model/`: bobot kedua model (baseline dan f_det^(1)) beserta hash SHA-256-nya.

Catatan keamanan: berkas `.pt` PyTorch adalah format pickle yang dapat menjalankan kode saat dimuat; cocokkan `sha256sum` dengan hash di `model/HASH_MODEL.md` sebelum memuatnya.

## Video

| Berkas | Durasi | Ukuran | Isi |
|---|---|---|---|
| `video/demo_overlay_panjang_3sesi.mp4` | 22 menit 49 detik | 72,1 MB | Overlay deteksi YOLO (kotak, kelas, confidence, mask) dan peta entropi SegFormer per piksel untuk tiga sesi (`al_session_01`, `al_session_02`, `al_session_03`); tiap sesi diawali kartu judul 3 detik. |
| `video/demo_naratif_catatan_peneliti.mp4` | 1 menit 23 detik | 1,1 MB | Lima frame contoh, masing-masing dengan kartu teks berisi nilai tersimpan (confidence, entropi, skor fusi) yang menjelaskan kenapa frame masuk atau tidak masuk antrean tinjauan. |
| `video/hasil_eksperimen.mp4` | 1 menit 15 detik | 0,5 MB | Animasi hasil eksperimen: kurva 90 run ablasi (6 metode x 3 budget x 5 seed), kurva retrain, mAP50-95 baseline dan fine-tune penuh (tanpa replay, replay 10%, replay 20%), rasio flag human-review sebelum dan sesudah pembaruan, dan dua gambar diam t-SNE/PCA. Tanpa citra kamera. |

Semua video 1280x720, h264, tanpa audio.

## Asal video

- Frame direkam kamera Intel RealSense D455 pada robot Clearpath Husky A200, tiga sesi pada 2026-09-11.
- Frame tersimpan itu diproses offline di laptop. Video ini bukan siaran live dan tidak dihasilkan secara real-time di robot.
- Video overlay memproses tiap frame ke-6 dari sumber dan diputar 5 fps; tidak ada frame yang diulang atau digandakan.
- Frame yang memuat deteksi kelas `person` (confidence >= 0,10) dibuang, sehingga ada lompatan waktu. Penyaringan ini tidak menjamin tidak ada wajah di video.
- Catatan peneliti pada video naratif adalah interpretasi peneliti atas isi frame.

Ringkasan per sesi pada video overlay:

| Sesi | Frame sumber | Diproses | Dirender | Dibuang (`person`) | Tak terbaca |
|---|---|---|---|---|---|
| al_session_01 | 21.725 | 3.621 | 3.379 | 241 | 1 |
| al_session_02 | 11.652 | 1.942 | 1.646 | 296 | 0 |
| al_session_03 | 11.762 | 1.961 | 1.777 | 181 | 3 |

## Lisensi

Belum ditentukan.
