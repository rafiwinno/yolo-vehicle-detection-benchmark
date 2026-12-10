# Perbandingan YOLOv8, YOLOv10, dan YOLO26 untuk Deteksi Kendaraan

Eksperimen awal yang membandingkan tiga model deteksi objek (varian *nano*) pada dataset lalu lintas Indonesia. Ketiga model dilatih dengan pengaturan yang sama, lalu dibandingkan dari sisi **akurasi**, **kecepatan inferensi**, dan **ketahanan terhadap kondisi gelap**.

## Model

| Model    | Bobot awal    | Ciri utama                                                |
| -------- | ------------- | --------------------------------------------------------- |
| YOLOv8n  | `yolov8n.pt`  | Anchor-free, memakai NMS                                  |
| YOLOv10n | `yolov10n.pt` | Bebas NMS (*dual label assignment*)                       |
| YOLO26n  | `yolo26n.pt`  | Bebas NMS, tanpa DFL, dioptimalkan untuk perangkat *edge* |

Semua bobot awal adalah model *pretrained* COCO dari Ultralytics.

## Dataset

- **Sumber:** [Vehicle Detection](https://universe.roboflow.com/isabinimam/vehicle-detection-ashiv) oleh isabinimam di Roboflow Universe, lisensi [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **Kelas (4):** bus, car, motorcycle, truck.
- **Isi:** 1.974 gambar lalu lintas Indonesia, sebagian besar frame dari ± 20 video, ditambah 17 foto tunggal.

Dataset tidak disertakan di repositori ini. Untuk membuat ulang versi yang dipakai:

1. Buka halaman dataset di atas, lalu klik **Fork Dataset**.
2. Di proyek hasil fork, buat versi baru (**Generate New Version**) dengan:
   - *Preprocessing*: **Auto-Orient** dan **Resize: Fit within 640×640** saja.
   - *Augmentation*: tidak ada.
3. Unduh dalam format **YOLOv8** (harus berisi 1.974 gambar).

Augmentasi bawaan Roboflow sengaja tidak dipakai. Augmentasi dilakukan oleh Ultralytics saat pelatihan, sehingga sama untuk ketiga model.

## Metode singkat

- **Pembagian data per video.** Frame yang berdekatan dalam satu video hampir identik. Agar tidak bocor ke data uji, semua frame dari satu video masuk ke satu bagian saja (latih, validasi, atau uji). Kombinasi video dipilih otomatis (seed 42) agar mendekati 70/15/15 dengan proporsi kelas seimbang. Foto tunggal selalu masuk data latih.
- **Pelatihan:** SGD, learning rate 0,01, momentum 0,9, batch 16, 50 epoch, patience 20, imgsz 640, seed 42.
- **Evaluasi:** Precision, Recall, F1, mAP@50, mAP@50-95, AP per kelas, jumlah parameter, GFLOPs, confusion matrix.
- **Kecepatan:** batch 1, FP32, conf 0,25, IoU 0,7. Waktu *preprocess*, *inference*, dan *postprocess* (termasuk NMS) dihitung, di GPU dan CPU, dalam satu sesi.
- **Uji kondisi gelap:** kecerahan gambar uji dikalikan 0,6 / 0,4 / 0,2 (gangguan buatan).

## Menjalankan di Kaggle

1. Unggah ZIP dataset sebagai Kaggle Dataset (Private).
2. Impor `notebook/eksperimen_awal_yolo.ipynb`, lalu tambahkan dataset lewat **Add Input**.
3. Isi `DATASET_DIR` di sel konfigurasi dengan path dataset di `/kaggle/input/...`.
4. **Settings:** Accelerator **GPU T4 x2**, Internet **On**. GPU P100 tidak didukung oleh PyTorch versi terbaru di Kaggle.
5. **Save Version → Save & Run All**. Hasil tersimpan di `hasil_eksperimen.zip`.

Perkiraan durasi di GPU T4: ± 1–1,5 jam.

## Hasil

Notebook menghasilkan `hasil_eksperimen.zip` berisi:

- Tabel CSV: ringkasan, akurasi per model dan per kelas, kecepatan inferensi, uji kondisi gelap, pembagian video.
- Grafik: distribusi kelas, kurva pelatihan, confusion matrix, akurasi vs kecepatan, kurva kondisi gelap.
- Bobot terbaik tiap model (`*_best.pt`) dan informasi lingkungan (versi library, GPU, konfigurasi).

## Keterbatasan

- Lokasi rekaman sedikit dan semuanya siang hari, dari satu hari rekaman.
- Kelas sepeda tidak tersedia.
- Uji kondisi gelap memakai gangguan buatan, bukan foto malam asli.
- Setiap model dilatih satu kali (satu seed).

## Struktur repositori

```
.
├── README.md
└── notebook/
    └── eksperimen_awal_yolo.ipynb
```
