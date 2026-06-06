# Sistem Klasifikasi Sampah (Notebook TensorFlow)

Repository ini berisi proyek deteksi/klasifikasi sampah berbasis deep learning yang dijalankan dari notebook Jupyter:

- `src/Deteksi_Sampah.ipynb`
- `Dataset/Sumber Dataset.txt` (berisi tautan Kaggle dataset)

## Prasyarat

- Python 3.9+ (disarankan 3.10)
- Google Colab (direkomendasikan) atau Jupyter/VS Code Notebook di lokal
- Koneksi internet
- Akses GPU (agar training lebih cepat)

## Install dependency

Jalankan di sel/terminal:

```bash
pip install tensorflow matplotlib seaborn numpy scikit-learn kagglehub
```

> `tensorflow` biasanya sudah mencakup `pillow` dan `packaging` yang dibutuhkan notebook ini.

## Menjalankan proyek

### Opsi A — Google Colab (paling mudah)

1. Buka `src/Deteksi_Sampah.ipynb` di Colab.
2. Pastikan runtime memakai **GPU**.
3. Jalankan sel import & setup library.
4. Jalankan seluruh sel berikutnya secara berurutan.
5. Notebook akan:
   - Mengunduh dataset `asdasdasasdas/garbage-classification` ke path bawaan Kaggle (`/kaggle/input/...`)
   - Menyeimbangkan dataset ke `/kaggle/working/balanced_garbage_dataset`
   - Menyiapkan pipeline train/validasi (`20%` validasi)
   - Melatih model transfer learning (EfficientNetB0 + fine-tuning)
   - Menampilkan metrik, loss/accuracy plot, confusion matrix, dan contoh prediksi

### Opsi B — Lokal (Jupyter Notebook)

1. Unduh dataset terlebih dulu dari:
   - `https://www.kaggle.com/datasets/asdasdasasdas/garbage-classification`
2. Ekstrak dataset sehingga struktur folder kelas `TRAIN/TEST`/kelas sesuai aslinya tetap ada.
3. Di notebook, ubah `ORIGINAL_DATA_DIR` dan `BALANCED_DATA_DIR` ke path lokal Anda.
4. Jalankan semua sel berurutan dari atas ke bawah.

## Keterangan hasil

- File model final tidak otomatis disimpan ke disk oleh notebook saat ini.
- Jika ingin menyimpan model, tambahkan:

```python
model.save("model_deteksi_sampah.keras")
```

## Catatan penting

- Dataset default ada di:
  - `ORIGINAL_DATA_DIR = "/kaggle/input/garbage-classification/Garbage classification/Garbage classification"`
  - `BALANCED_DATA_DIR = "/kaggle/working/balanced_garbage_dataset"`
- Jika token Kaggle tidak terdeteksi (khusus lokal), gunakan kredensial Kaggle sesuai dokumentasi `kagglehub`.
