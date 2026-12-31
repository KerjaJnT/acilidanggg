# Acil Idang Store

Website toko sepatu online modern berbasis HTML, CSS, dan JavaScript statis — **siap langsung dijalankan di GitHub Pages** tanpa server atau build step tambahan.

## Fitur Utama

- **Katalog Responsif (Mobile-first)**: Filter kategori, filter **ukuran ready**, filter merek, filter promo/favorit, pencarian multi-field (nama/merek/SKU/warna), dan pengurutan (Terbaru, Termurah, Termahal, Diskon terbesar, Nama A–Z).
- **Detail Produk Lengkap**: Galeri foto swipe + thumbnail, indikator diskon otomatis (`-%`), pemilihan ukuran dengan cek stok per ukuran, tombol **Salin Link** (`?sku=...`) untuk dibagikan ke WhatsApp/Instagram.
- **Keranjang Drawer & Checkout WhatsApp**: Perhitungan subtotal, estimasi berat & pembulatan tarif kg J&T Express + link cek ongkir resmi, validasi stok, **auto-simpan alamat pembeli**, format pesan pesanan rapi, tombol salin teks pesanan, dan riwayat pesanan tersimpan di perangkat pembeli.
- **Kepercayaan Pembeli & SEO**: Section **Testimoni Pelanggan**, **FAQ & Kebijakan Retur/Tukar Ukuran**, tombol **Chat WA Mengambang**, link sosial media (Instagram/TikTok/Marketplace), preview share **`foto/og-banner.jpg`**, `robots.txt`, dan `sitemap.xml`.
- **Panel Admin Terintegrasi GitHub**:
  - Login admin (`Adminbjm`, password hash sama seperti versi sebelumnya).
  - Ringkasan statistik & peringatan stok menipis/habis.
  - Tambah, ubah, duplikat, dan hapus produk beserta kompresi foto otomatis (hingga 10 foto per produk).
  - Pengaturan live banner, nomor WA, kota asal pengiriman, sosial media, kebijakan retur, testimoni, promo, info top bar, dan profil toko.
  - Publikasi langsung `products.json` & folder `foto/` ke repo GitHub dari browser.
  - Backup & restore `products.json` lokal serta rekap penjualan dengan ekspor CSV.

## Struktur Folder

```text
acil-idang-store/
├── index.html          # Struktur HTML semantik, SEO, dan dialog
├── css/
│   └── style.css       # Stylesheet modern & responsif
├── js/
│   ├── default-data.js # Data cadangan saat dibuka offline / file://
│   ├── app.js          # Logika storefront, keranjang, checkout WA
│   └── admin.js        # Panel admin, upload GitHub API, backup/rekap
├── foto/
│   └── og-banner.jpg   # Preview share WhatsApp/sosmed & banner default
├── products.json       # Database katalog toko
├── robots.txt          # Petunjuk crawler mesin pencari (sesuaikan URL)
├── sitemap.xml         # Peta situs SEO (sesuaikan URL)
├── .nojekyll           # Menonaktifkan Jekyll di GitHub Pages
└── README.md
```

## Cara Upload ke GitHub & Aktifkan GitHub Pages

1. Buat repository baru di GitHub (mis. `acil-idang-store`), pilih **Public**.
2. Upload seluruh isi folder ini ke branch `main` (lewat tombol **Add file → Upload files** di GitHub atau lewat Git CLI).
3. Masuk ke **Settings → Pages**.
4. Pada bagian **Build and deployment**, pilih:
   - Source: **Deploy from a branch**
   - Branch: **`main`** / folder **`/ (root)`**
5. Klik **Save**. Dalam 1–2 menit, toko online Anda akan aktif di `https://username-anda.github.io/acil-idang-store/`.
6. *(Disarankan)* Ganti `username-anda.github.io/acil-idang-store` pada file `robots.txt` dan `sitemap.xml` dengan URL GitHub Pages asli Anda.

## Cara Mengaktifkan Upload Produk dari Panel Admin

1. Buka GitHub → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Pada **Repository access**, pilih **Only select repositories** → pilih repo toko Anda.
3. Pada **Permissions → Repository permissions**, aktifkan **Contents: Read and write**.
4. Salin token (`github_pat_...`).
5. Di website toko, klik **Panel Admin** di bagian footer, login, lalu buka tab **GitHub & Backup**:
   - Repository GitHub: `username-anda/acil-idang-store`
   - Branch: `main`
   - Tempel Personal Access Token Anda.
   - Jangan centang **Ingat token di perangkat ini** jika membuka di komputer umum.

> **Catatan Keamanan**: Login username/password di halaman statis hanya berfungsi sebagai pengaman antarmuka. Keamanan sebenarnya ada pada **GitHub Personal Access Token** Anda—jangan pernah membagikan atau menaruh token di dalam kode repository!
