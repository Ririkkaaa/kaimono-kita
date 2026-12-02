# Kaimono Kita

Situs statis siap diunggah ke GitHub dan dipublikasikan lewat Cloudflare Pages. Seluruh isi folder ini harus berada di root repository, termasuk `index.html` dan folder `assets`.

## GitHub

Buat repository kosong, lalu unggah seluruh isi folder ini. Atau jalankan di folder ini:

```sh
git init
git add .
git commit -m "Website Kaimono Kita"
git branch -M main
git remote add origin URL_REPOSITORY_GITHUB
git push -u origin main
```

## Cloudflare Pages

Hubungkan repository GitHub melalui Workers & Pages > Create > Pages > Connect to Git. Gunakan pengaturan berikut:

- Production branch: `main`
- Framework preset: None
- Build command: kosong (atau `exit 0` jika wajib diisi)
- Build output directory: `.`
- Root directory: kosong (repository root)

Situs ini tidak memerlukan instalasi paket atau environment variable. Nomor WhatsApp dan data produk berada di `app.js`. Harga dan ketersediaan perlu dikonfirmasi sebelum pemesanan.
