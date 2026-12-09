# Panduan Hosting Retail Intelligence (Flask) ke GitHub dan Render

Paket ini sudah memuat aplikasi Flask beserta `charts.py`, template HTML, CSS, JavaScript,
foto, dataset UTS, dan berkas konfigurasi deployment. Nama file utama adalah `app.py`.

## 1. Tes di komputer terlebih dahulu (Windows)

1. Ekstrak ZIP ini.
2. Buka folder `UTS_Retail_Intelligence_Render` di VS Code.
3. Buka Terminal di VS Code, pastikan terminal berada di folder yang berisi `app.py`.
4. Jalankan:

   ```powershell
   py -3.11 -m venv .venv
   .\.venv\Scripts\Activate.ps1
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   python app.py
   ```

5. Buka `http://127.0.0.1:5000`.

Jika PowerShell menolak aktivasi environment, jalankan terminal CMD lalu:
`\.venv\Scripts\activate.bat`.

## 2. Upload ke GitHub

1. Masuk ke https://github.com dan login.
2. Klik **New repository**.
3. Isi nama repository, misalnya `retail-intelligence-uts`.
4. Pilih **Public** (atau Private jika memang dibutuhkan), lalu klik **Create repository**.
5. Di halaman repository, klik **Add file → Upload files**.
6. Ekstrak ZIP ini terlebih dahulu, lalu buka folder hasil ekstrak.
7. Upload isi folder proyek (file `app.py`, `charts.py`, folder `templates`, `static`, dan file konfigurasi) ke repository. Jangan upload folder `.venv`.
8. Klik **Commit changes**.

Pastikan `app.py`, `charts.py`, `requirements.txt`, `render.yaml`, `Procfile`, `runtime.txt`,
`templates/`, dan `static/` berada di root repository, bukan di dalam folder bertingkat lain.

## 3. Deploy di Render

1. Masuk ke https://render.com dan login.
2. Pilih **New + → Web Service**.
3. Hubungkan akun GitHub jika diminta.
4. Pilih repository `retail-intelligence-uts`.
5. Render membaca konfigurasi dari `render.yaml`. Jika form pengaturan ditampilkan, gunakan:
   - **Runtime:** Python
   - **Build Command:** `pip install --upgrade pip && pip install -r requirements.txt`
   - **Start Command:** `gunicorn --workers 1 --threads 4 --timeout 120 app:app`
   - **Instance type:** Free (jika tersedia pada akun).
6. Klik **Create Web Service** dan tunggu proses build serta deploy selesai.
7. Jika status sudah **Live**, buka URL `https://nama-service.onrender.com` yang diberikan Render.

## 4. Tes setelah Live

- Halaman awal harus menampilkan cover Retail Intelligence.
- Isi nama analis lalu masuk ke dashboard.
- Coba upload dataset `.xlsx`, `.xls`, atau `.csv`.
- Jalankan EDA/cleaning, Apriori, dan K-Means.
- Periksa halaman BI, rekomendasi, serta unduhan Excel/PDF.

## Catatan penting

- Start command `gunicorn ... app:app` berarti: file Python bernama `app.py`, objek Flask bernama `app`.
- `FLASK_SECRET_KEY` dibuat otomatis oleh konfigurasi Render.
- Workspace aplikasi saat ini disimpan di memori proses untuk demo akademik satu pengguna. Data kerja akan hilang ketika server restart/redeploy, dan tidak dibagikan antar-instance. Unggah ulang dataset jika workspace kosong setelah restart.
- Paket menggunakan satu worker Gunicorn agar workspace dalam memori tidak terpecah antar-worker. Ini cocok untuk demonstrasi, bukan penggunaan multi-user/produksi.
- Render Free dapat menidurkan layanan yang tidak aktif; akses pertama setelah idle mungkin membutuhkan waktu beberapa saat.
- File dataset Excel UTS disertakan karena dipakai oleh skrip pengujian. Kamu boleh menyimpannya di repository untuk tugas, tetapi jangan masukkan data pribadi/rahasia.
- Jangan mengunggah `.venv`, password, token, atau file `.env` ke GitHub.
