# Landing Page — The Sales Playbook

Halaman statis (HTML + CSS + JS tanpa build). Struktur:

```
index.html        halaman utama
assets/           cover & foto penulis
vercel.json       konfigurasi Vercel (clean URL, header keamanan, cache)
.gitignore
```

## 1. Isi data sebelum deploy

Buka `index.html`, lalu:

1. **Google Tag Manager**: ganti `GTM-XXXXXXX` dengan ID container kamu di **2 tempat** (di `<head>` paling atas dan tepat setelah `<body>`).
2. **Harga & tombol beli**: cari `const CONFIG` di bagian bawah file, isi:
   - `price` contoh `'Rp99.000'` (kosong = tampil "Tanya harga")
   - `priceStrike` harga coret (opsional)
   - `checkoutUrl` link checkout (opsional)
   - `whatsapp` nomor format `62812xxxxxxx` tanpa `+` (opsional)
3. **Preview link (WA/IG)**: setelah punya domain, ubah `og:image` menjadi alamat lengkap, contoh
   `https://domainkamu.com/assets/cover-depan.jpg`. Tanpa alamat lengkap, gambar preview sering tidak muncul.

## 2. Upload ke GitHub

**Tanpa terminal (paling mudah):**
1. Login ke github.com → tombol **New** → nama repo misal `sales-playbook-lp` → pilih Private atau Public → **Create repository**.
2. Klik **uploading an existing file** → seret `index.html`, `vercel.json`, `README.md`, `.gitignore`, dan folder `assets` → **Commit changes**.
   (File `.gitignore` kadang tersembunyi di komputer; tidak masalah kalau tidak ikut.)

**Pakai terminal:**
```bash
cd landing-page
git init
git add .
git commit -m "Landing page The Sales Playbook"
git branch -M main
git remote add origin https://github.com/USERNAME/sales-playbook-lp.git
git push -u origin main
```

## 3. Hubungkan ke Vercel

1. Login ke vercel.com pakai akun GitHub.
2. **Add New… → Project** → pilih repo `sales-playbook-lp` → **Import**.
3. Pengaturan:
   - Framework Preset: **Other**
   - Root Directory: `./` (kalau repo berisi folder `landing-page`, pilih folder itu)
   - Build Command: kosongkan · Output Directory: kosongkan
4. **Deploy**. Situs tayang di `https://nama-project.vercel.app`.

Setiap kali ada perubahan yang di-push / di-upload ke branch `main`, Vercel otomatis deploy ulang.

## 4. Custom domain (opsional)

Vercel → Project → **Settings → Domains** → masukkan domain (misal `salesplaybook.id`) → ikuti instruksi DNS yang muncul (record A atau CNAME) di tempat kamu membeli domain. SSL dipasang otomatis.

## 5. Cek GTM sudah jalan

1. Di GTM, klik **Preview**, masukkan URL situs Vercel kamu.
2. Klik tombol "Pesan" di halaman; di panel Tag Assistant harus muncul event berikut:

| Event | Kapan terkirim | Data tambahan |
|---|---|---|
| `cta_click` | klik tombol apa pun yang punya `data-cta` | `cta_location`, `cta_channel`, `cta_text`, `product_name` |
| `begin_checkout` | klik tombol beli (Instagram / WhatsApp / checkout) | `checkout_channel`, `product_name`, `value_text` |
| `view_offer` | bagian harga terlihat di layar | – |
| `tab_select` | pilih "Saya sales" / "Saya pemilik usaha" | `tab` |

3. Di GTM buat **Trigger → Custom Event** dengan nama event di atas, lalu sambungkan ke tag GA4 / Meta Pixel sesuai kebutuhan, lalu **Submit/Publish**.
