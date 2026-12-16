# Hash bobot model

Bobot model tersedia di folder ini (`model/`), dan hash di bawah disediakan untuk verifikasi.

## f_det^(0), baseline

- Peran: detektor baseline sebelum active learning.
- Berkas: `model/f_det0_baseline.pt`
- Ukuran: 45193718 byte
- SHA-256: `d25664b263c55d2e275bf2543b1883072d719b9a9f49822583b98481a35de139`
- Status verifikasi: cocok (hash dihitung ulang dari berkas bobot lokal, sama persis dengan hash acuan).
- Jenis model dan versi Ultralytics: tidak ditemukan di arsip lokal.

## f_det^(1), retrain dengan replay 10%

- Peran: detektor hasil retrain iterasi pertama active learning, dengan replay 10% data awal.
- Berkas: `model/f_det1_replay10.pt`
- Ukuran: 45176502 byte
- SHA-256: `e24595e757e514130290ff3ed03f6de4b39d483751eba6838108f9bbe8072446`
- Status verifikasi: cocok (hash dihitung ulang dari berkas bobot lokal, sama persis dengan hash acuan).
- Jenis model: YOLO segmentasi (`task: segment` di `args.yaml` run retrain).
- Versi Ultralytics: tidak ditemukan di arsip lokal.

## Catatan keamanan

Berkas `.pt` PyTorch adalah format pickle yang dapat menjalankan kode saat dimuat. Hitung `sha256sum` dan cocokkan dengan hash di atas sebelum memuat, dan hanya muat dari sumber yang dipercaya.

## Cara verifikasi

```bash
sha256sum model/f_det0_baseline.pt
sha256sum model/f_det1_replay10.pt
```

Bandingkan keluaran dengan hash di atas.
