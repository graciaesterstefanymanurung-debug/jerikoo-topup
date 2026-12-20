# JERIKOO TOPUP — Website starter

Website frontend responsif untuk toko top up game. Dibuat dengan HTML, CSS, dan JavaScript biasa agar mudah dipelajari dan di-host.

## Menjalankan di komputer
1. Ekstrak ZIP.
2. Buka `index.html` di browser, atau jalankan server lokal:
   - `python -m http.server 8000`
   - Buka `http://localhost:8000`

## Hosting gratis (frontend)
1. Buat akun GitHub dengan bantuan orang tua/wali bila diperlukan.
2. Upload isi folder ini ke repository GitHub.
3. Buat akun Vercel atau Netlify dan hubungkan repository.
4. Deploy sebagai static site. Tidak perlu build command; publish/output directory adalah root (`.`).
5. Hosting akan memberikan alamat subdomain gratis.

## Batasan penting
Ini adalah **starter frontend**, bukan sistem toko produksi:
- Data pesanan hanya disimpan di localStorage browser.
- Tidak ada login admin yang aman atau database pusat.
- Pilihan QRIS/e-wallet/bank hanya tampilan pilihan, tidak menerima uang.
- Tidak ada pengiriman diamond/UC/Robux otomatis.
- Harga katalog adalah data contoh dan harus diverifikasi sebelum dipakai.

## Sebelum menerima transaksi sungguhan
Perlu backend/API server, database, autentikasi admin, validasi server-side, payment gateway resmi, dan API distributor game. Jangan pernah menaruh secret key, password, atau API key di file frontend. Pembukaan akun pembayaran/bisnis mungkin mensyaratkan orang dewasa; minta orang tua/wali membantu proses resmi tersebut.
