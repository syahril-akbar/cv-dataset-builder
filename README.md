# Universal Dataset Collector 📸

**Universal Dataset Collector** adalah alat berbasis Python yang dirancang untuk mempermudah proses pengumpulan data citra (image dataset) untuk keperluan Computer Vision, Machine Learning, dan Deep Learning.

Aplikasi ini menyediakan antarmuka terminal (CLI) yang interaktif untuk membuat kelas dataset baru dan mengambil gambar secara real-time menggunakan kamera/webcam.

## ✨ Fitur Utama
*   **Interaktif**: Menu berbasis terminal untuk navigasi yang mudah.
*   **Fleksibel**: Buat kelas (folder) dataset baru langsung dari aplikasi.
*   **Real-time**: Tampilan kamera langsung dengan panduan area pengambilan gambar (ROI - Region of Interest).
*   **Mode Beruntun**: Tekan dan tahan tombol untuk mengambil banyak gambar dengan cepat.
*   **Mirror Effect**: Tampilan kamera otomatis di-flip horizontal untuk memudahkan pemosisian objek.
*   **Counter Otomatis**: Menampilkan jumlah gambar yang sudah diambil untuk setiap kelas.

## 🛠️ Persyaratan Sistem
*   Python 3.x
*   Webcam / Kamera Laptop

## 📦 Instalasi

1.  **Clone repository ini** (atau unduh file `data_collector.py`):
    ```bash
    git clone https://github.com/syahril-akbar/cv-dataset-builder.git
    cd cv-dataset-builder
    ```

2.  **Buat Virtual Environment (Opsional tapi Disarankan)**:
    *   **Windows**:
        ```bash
        python -m venv venv
        venv\Scripts\activate
        ```
    *   **Linux/macOS**:
        ```bash
        python3 -m venv venv
        source venv/bin/activate
        ```

3.  **Install Library yang Dibutuhkan**:
    Jalankan perintah berikut untuk menginstal `opencv-python` dan dependensi lainnya:
    ```bash
    pip install -r requirements.txt
    ```
    *Jika `pip` tidak dikenali, coba gunakan `pip3`.*

## 🚀 Cara Menjalankan

1.  Pastikan terminal berada di dalam folder project.
2.  Jalankan aplikasi dengan perintah:
    ```bash
    python data_collector.py
    ```

## 📖 Panduan Penggunaan

1.  **Menu Utama**:
    *   Aplikasi akan menampilkan daftar kelas yang sudah ada (jika ada).
    *   Ketik **`N`** lalu tekan Enter untuk membuat **Kelas Baru**.
    *   Ketik **Nomor** kelas yang ingin ditambahkan datanya, lalu tekan Enter.
    *   Ketik **`Q`** untuk **Keluar**.

2.  **Mode Pengambilan Gambar**:
    *   Sebuah jendela kamera akan muncul dengan **KOTAK HIJAU** di tengah.
    *   Arahkan objek/tangan Anda ke dalam kotak hijau tersebut.
    *   **Tekan & Tahan tombol `S`** pada keyboard untuk menyimpan gambar.
    *   Indikator **REC** (lingkaran merah) akan muncul saat gambar disimpan.
    *   Tekan **`Q`** untuk kembali ke menu utama.

## 📂 Struktur Folder
Dataset akan disimpan secara otomatis di dalam folder `dataset/` dengan struktur sebagai berikut:

```
cv-dataset-builder/
├── data_collector.py
├── requirements.txt
├── README.md
└── dataset/
    ├── 1_Apel/
    │   ├── 1709123456789.jpg
    │   ├── 1709123456790.jpg
    │   └── ...
    ├── 2_Jeruk/
    └── ...
```

## ⚠️ Troubleshooting
*   **Error: Kamera tidak terdeteksi!**: Pastikan webcam tidak sedang digunakan oleh aplikasi lain (seperti Zoom, Google Meet, dll).
*   **ImportError: No module named cv2**: Pastikan Anda sudah menjalankan `pip install -r requirements.txt`.

---
**Selamat Mengumpulkan Data!** 🚀
