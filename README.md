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

## Hasil uji kelayakan awal

> Hasil di bawah berasal dari **satu kali pelatihan per model (seed 42, 50 epoch)** di Kaggle (GPU Tesla T4, PyTorch 2.11, Ultralytics 8.4.233). Selisih kecil antarmodel belum bisa disimpulkan sebelum diulang dengan beberapa seed.

**Akurasi pada data uji** (296 gambar dari 6 video yang tidak dipakai saat pelatihan):

| Model    | Precision | Recall | F1    | mAP@50 | mAP@50-95 | Parameter | GFLOPs | Epoch terbaik       |
| -------- | --------- | ------ | ----- | ------ | --------- | --------- | ------ | ------------------- |
| YOLOv8n  | 0,676     | 0,644  | 0,636 | 0,668  | 0,519     | 3,14 juta | 8,8    | 21 (berhenti di 41) |
| YOLOv10n | 0,739     | 0,775  | 0,756 | 0,809  | 0,636     | 2,74 juta | 8,6    | 47                  |
| YOLO26n  | 0,811     | 0,740  | 0,739 | 0,814  | 0,632     | 2,54 juta | 6,0    | 32                  |

**AP@50 per kelas:**

| Model    | Bus   | Car   | Motorcycle | Truck |
| -------- | ----- | ----- | ---------- | ----- |
| YOLOv8n  | 0,231 | 0,845 | 0,913      | 0,682 |
| YOLOv10n | 0,602 | 0,920 | 0,910      | 0,802 |
| YOLO26n  | 0,557 | 0,932 | 0,929      | 0,840 |

**Kecepatan inferensi** (batch 1, PyTorch FP32):

| Model    | GPU T4 (ms) | FPS GPU | CPU (ms) | FPS CPU | Postprocess GPU (ms) |
| -------- | ----------- | ------- | -------- | ------- | -------------------- |
| YOLOv8n  | 8,19        | 122,1   | 63,3     | 15,8    | 1,10                 |
| YOLOv10n | 10,13       | 98,7    | 57,2     | 17,5    | 1,15                 |
| YOLO26n  | 12,12       | 82,5    | 56,5     | 17,7    | 1,14                 |

**Uji kondisi gelap** (mAP@50-95, kecerahan gambar uji dikalikan faktor):

| Model    | Asli  | × 0,6 | × 0,4 | × 0,2 | Penurunan di × 0,2 |
| -------- | ----- | ----- | ----- | ----- | ------------------ |
| YOLOv8n  | 0,519 | 0,530 | 0,539 | 0,486 | 6,4%               |
| YOLOv10n | 0,636 | 0,640 | 0,626 | 0,549 | 13,6%              |
| YOLO26n  | 0,632 | 0,650 | 0,652 | 0,602 | 4,7%               |

**Temuan utama:**

- YOLOv10n dan YOLO26n memiliki akurasi setara (selisih mAP@50-95 0,004). YOLOv8n tertinggal sekitar 0,12, terutama karena 82% bus terdeteksi sebagai truk (YOLO26n 54%, YOLOv10n 20%).
- Di GPU dengan PyTorch FP32, YOLOv8n paling cepat. Di CPU, YOLO26n paling cepat, sesuai GFLOPs-nya yang paling rendah.
- Waktu *postprocess* ketiga model hampir sama (± 1,1 ms), karena dengan conf 0,25 dan ± 6 objek per gambar, NMS hanya memproses sedikit kotak.
- Pada kecerahan × 0,2, YOLO26n paling tahan (turun 4,7%) dan YOLOv10n paling rentan (turun 13,6%).

<p align="center">
  <img src="hasil/gambar/akurasi_vs_kecepatan.png" width="48%">
  <img src="hasil/gambar/kurva_kondisi_gelap.png" width="48%">
</p>

Semua tabel lengkap (CSV) ada di [`hasil/tabel/`](hasil/tabel), grafik di [`hasil/gambar/`](hasil/gambar), dan versi library serta konfigurasi di [`hasil/lingkungan_dan_konfigurasi.json`](hasil/lingkungan_dan_konfigurasi.json).

## Keterbatasan

- Lokasi rekaman sedikit dan semuanya siang hari, dari satu hari rekaman.
- Kelas sepeda tidak tersedia.
- Uji kondisi gelap memakai gangguan buatan, bukan foto malam asli.
- Setiap model dilatih satu kali (satu seed).

## Struktur repositori

```
.
├── README.md
├── notebook/
│   └── eksperimen_awal_yolo.ipynb      # notebook Kaggle
└── hasil/
    ├── lingkungan_dan_konfigurasi.json # versi library, GPU, konfigurasi
    ├── tabel/                          # CSV: akurasi, per kelas, kecepatan, uji gelap, pembagian video
    └── gambar/                         # grafik: kurva pelatihan, confusion matrix, uji gelap, dll.
```
