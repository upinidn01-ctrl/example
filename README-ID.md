# Example — Website Bisnis

Template website bisnis statis, responsif, 13 halaman HTML, disiapkan untuk GitHub Pages.

## Isi
- Home, About, Services, Service Detail, Products, Product Detail, Portfolio, Blog, Article Detail, Contact, FAQ, Privacy Policy, Terms.
- SEO dasar per halaman, sitemap.xml, robots.txt, Open Graph dasar.
- Google Maps embed contoh.
- Form kontak membuka aplikasi email (mailto), belum menyimpan data ke server.
- Integrasi link sosial (ganti URL placeholder).
- Decap CMS starter di `/admin` untuk mengelola koleksi artikel.

## Sebelum deploy
1. Ganti `YOUR-USERNAME` dan `YOUR-REPO` di canonical URL, sitemap.xml, dan robots.txt.
2. Ganti email `YOUR-EMAIL@example.com` di `assets/site.js` dan halaman contact.
3. Ganti nomor WhatsApp, tautan sosial, alamat, peta, layanan, produk, portofolio, dan seluruh teks contoh.
4. Edit `admin/config.yml`: isi `repo` dengan `username/repository`.
5. **CMS memerlukan OAuth server**: Decap CMS dengan backend GitHub tidak bisa login hanya dengan GitHub Pages. Isi `base_url` dengan alamat OAuth server yang kompatibel dan konfigurasikan GitHub OAuth App. Jangan menaruh GitHub Client Secret di file frontend publik.
6. Tambahkan Google Analytics 4 Measurement ID (format G-XXXXXXXXXX) setelah punya properti GA4. Pasang snippet resmi GA4 pada setiap halaman atau lewat template sebelum publish. Jangan mengaktifkan tracking sebelum meninjau consent/privacy yang sesuai.
7. Uji seluruh tautan, formulir, tampilan mobile, dan metadata.

## Deploy GitHub Pages
- Upload isi folder ini ke root repository.
- Repository → Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save.
- Tunggu deployment selesai, lalu buka URL Pages.

## Catatan penting
Ini adalah starter yang bisa di-deploy sebagai website statis. CMS, form backend, dan Analytics belum aktif sepenuhnya sampai konfigurasi layanan eksternal dilakukan. Form saat ini memakai mailto, bukan penyimpanan pesan online.
