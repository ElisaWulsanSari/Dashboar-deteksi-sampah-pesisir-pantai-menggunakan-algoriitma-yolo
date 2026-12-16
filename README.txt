Dashboard deteksi sampah pantai (YOLOv8s vs YOLO11s)

1. pip install -r requirements.txt
2. streamlit run app.py

Opsional:
- Letakkan folder dataset Roboflow (berisi data.yaml) di folder "dataset" agar halaman
  "Isi dataset" menampilkan galeri gambar asli. Atau unduh lewat form di halaman itu.
- Letakkan hasil_perbandingan_yolov8_vs_yolov11.csv di folder ini, atau unggah lewat
  halaman "Perbandingan model".
- Jangan menaruh API key Roboflow di dalam kode.
