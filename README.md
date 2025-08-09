# Teknologi Kawasan Bahagia - Website

Website profesional untuk perusahaan Teknologi Kawasan Bahagia yang menyediakan solusi teknologi inovatif untuk menciptakan kawasan yang lebih bahagia, cerdas, dan berkelanjutan.

## Teknologi yang Digunakan

- **Vite** - Build tool modern untuk development yang cepat
- **Tailwind CSS** - Framework CSS utility-first untuk styling responsif
- **HTML5** - Markup semantic dan modern
- **JavaScript** - Interaktivitas dan fungsionalitas dinamis

## Fitur Website

- ✅ **5 Halaman Fungsional**: Beranda, Tentang, Layanan, Produk, Kontak
- ✅ **Desain Responsif**: Optimal di desktop dan mobile
- ✅ **Modern UI/UX**: Interface yang clean dan user-friendly
- ✅ **SEO Optimized**: Meta tags dan struktur yang SEO-friendly
- ✅ **Fast Loading**: Optimasi performa dengan Vite
- ✅ **Custom SVG Icons**: Icon dan ilustrasi custom sesuai tema

## Struktur Halaman

1. **Beranda (index.html)** - Landing page dengan hero section dan overview
2. **Tentang (about.html)** - Profil perusahaan, visi misi, dan nilai-nilai
3. **Layanan (services.html)** - Daftar layanan teknologi yang ditawarkan
4. **Produk (products.html)** - Showcase produk dengan pricing
5. **Kontak (contact.html)** - Form kontak dan informasi perusahaan

## Cara Menjalankan

### Prerequisites
Pastikan Node.js sudah terinstall di sistem Anda.

### Development Mode

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Jalankan Development Server**
   ```bash
   npm run dev
   ```
   
   Website akan berjalan di `http://localhost:5173`

### Production Build

1. **Build untuk Production**
   ```bash
   npm run build
   ```
   
   File hasil build akan tersimpan di folder `dist/`

2. **Preview Production Build**
   ```bash
   npm run preview
   ```

### Deploy ke Netlify

1. **Upload folder `dist/` ke Netlify** setelah menjalankan `npm run build`
2. **Atau connect repository** dan set build command: `npm run build` dan publish directory: `dist`

## Struktur Folder

```
build_proyek_X26/
├── public/
│   ├── images/           # Gambar dan ilustrasi SVG
│   └── favicon.svg       # Favicon website
├── src/
│   └── style.css         # Tailwind CSS dan custom styles
├── index.html            # Halaman beranda
├── about.html            # Halaman tentang
├── services.html         # Halaman layanan
├── products.html         # Halaman produk
├── contact.html          # Halaman kontak
├── package.json          # Dependencies dan scripts
├── vite.config.js        # Konfigurasi Vite
├── tailwind.config.js    # Konfigurasi Tailwind CSS
├── postcss.config.js     # Konfigurasi PostCSS
└── README.md            # Dokumentasi ini
```

## Kustomisasi

### Warna Brand
Warna utama dapat diubah di `tailwind.config.js`:
```javascript
colors: {
  primary: '#3B82F6',    // Biru
  secondary: '#10B981',  // Hijau
  accent: '#F59E0B'      // Kuning
}
```

### Konten
- Edit file HTML untuk mengubah konten
- Ganti gambar di folder `public/images/`
- Sesuaikan informasi kontak di semua halaman

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Performance

- ⚡ Fast loading dengan Vite
- 📱 Mobile-first responsive design
- 🎨 Optimized SVG graphics
- 💾 Minimal bundle size

## Domain

Nama domain yang disarankan: **teknobahagia** (sesuai file NAMA_DOMAIN.md)

---

**Teknologi Kawasan Bahagia** - Membangun masa depan dengan teknologi cerdas
