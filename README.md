# ooDOOIT v2 — Build APK via GitHub Actions (Tanpa API Key)

Versi ini sudah menghapus kebutuhan **Gemini API Key** dan menggantinya dengan:
- **Chat Catat Cepat** — ketik `makan siang 25rb`, `bensin 50k`, atau `gaji 5jt` untuk langsung simpan transaksi.
- **Asisten Keuangan Lokal** — jawab ringkasan bulan ini, kategori paling boros, sisa budget, dan tips hemat langsung dari datamu.
- **Scan Struk OCR Offline (`Tesseract.js`)** — upload/foto struk untuk membaca total belanja otomatis tanpa API key.

## Cara Build APK di GitHub
1. Buat repository baru di GitHub (Public atau Private).
2. Ekstrak ZIP ini, lalu upload semua isinya (termasuk `.github/workflows/build-apk.yml`) ke branch `main`.
3. Buka tab **Actions** → tunggu workflow **Build Android APK** selesai (centang hijau).
4. Klik run tersebut → scroll ke **Artifacts** → download **`ooDOOIT-debug-apk`**.
5. Ekstrak dan install `app-debug.apk` di HP Android kamu.
