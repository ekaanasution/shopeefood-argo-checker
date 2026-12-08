# ShopeeFood Argo Checker

Aplikasi web/PWA untuk membantu driver mengevaluasi penawaran order berdasarkan argo, total jarak, estimasi waktu, konsumsi BBM, dan biaya tambahan.

## Fitur
- Input manual detail penawaran.
- Membaca screenshot order dengan OCR (Tesseract.js); hasil OCR wajib diverifikasi.
- Perhitungan argo per kilometer dan pendapatan kotor per jam.
- Estimasi biaya bensin serta sisa setelah biaya yang dimasukkan.
- Ambang kelayakan dapat disesuaikan.
- Riwayat tersimpan lokal di browser.

## Deploy ke GitHub Pages
Repository ini dilengkapi GitHub Actions workflow di `.github/workflows/deploy.yml`. Setelah workflow berjalan, buka **Settings → Pages** dan pastikan source menggunakan **GitHub Actions** bila belum otomatis terpilih. URL situs:
https://ekaanasution.github.io/shopeefood-argo-checker/

## Catatan penting
- Proyek ini independen, bukan aplikasi resmi atau afiliasi ShopeeFood.
- Tidak mengakses akun atau data order internal ShopeeFood.
- OCR bergantung pada kualitas screenshot dan koneksi internet untuk memuat pustaka/bahasa.
- Default Rp3.000/km dan Rp25.000/jam hanya contoh awal, bukan standar tarif resmi.
- Perhitungan biaya belum mencakup seluruh biaya kepemilikan kendaraan (servis, ban, depresiasi, pajak, risiko, dan lainnya).
- Riwayat tersimpan di localStorage browser pada perangkat yang digunakan, tidak tersinkron ke perangkat lain.
