# Pulau Cendekia - Game Edukasi untuk Anak

Game edukasi interaktif berbasis web yang dirancang khusus untuk anak-anak dengan desain minimalis ala BuildWithAngga.

## Fitur Utama

- **Profile Selection**: Pilih level kesulitan berdasarkan usia (TK, Kelas 2, Kelas 4)
- **Hub Interaktif**: Lobby bergaya Roblox dengan berbagai pulau mini-game
- **Desain Minimalis**: Mengikuti prinsip desain BuildWithAngga dengan warna pastel lembut
- **PWA Ready**: Dapat diinstall sebagai aplikasi offline

## Teknologi yang Digunakan

- HTML5
- Tailwind CSS (via CDN)
- Vanilla JavaScript
- Service Worker untuk PWA

## Cara Menjalankan

1. Buka file `index.html` di browser modern (Chrome, Firefox, Edge, Safari)
2. Atau gunakan local server:
   ```
   python -m http.server 8000
   ```
   Kemudian buka `http://localhost:8000`

## Cara Menginstall sebagai PWA

### Desktop (Chrome/Edge):
1. Buka aplikasi di browser
2. Klik ikon install di address bar (sebelah kanan)
3. Klik "Install"

### Mobile (Android):
1. Buka aplikasi di Chrome
2. Tap menu (3 titik)
3. Pilih "Add to Home screen"
4. Tap "Add"

### Mobile (iOS/Safari):
1. Buka aplikasi di Safari
2. Tap tombol Share
3. Scroll dan tap "Add to Home Screen"
4. Tap "Add"

## Struktur File

```
pulau-cendekia/
├── index.html          # File utama aplikasi
├── manifest.json       # PWA manifest
├── service-worker.js   # Service worker untuk offline support
└── README.md          # Dokumentasi
```

## Customization

### Menambah Icon PWA

Buat icon dengan ukuran:
- 192x192 pixels → simpan sebagai `icon-192.png`
- 512x512 pixels → simpan sebagai `icon-512.png`

Letakkan di root folder bersama `index.html`.

### Menambah Mini-Game Baru

Edit bagian "Horizontal Scrolling Container" di `index.html` dan tambahkan card baru dengan struktur yang sama.

## Desain Principles (BuildWithAngga Style)

- Background: Pure white / off-white
- Typography: Poppins font
- Shapes: Rounded corners (rounded-2xl, rounded-3xl)
- Shadows: Soft, elegant (shadow-sm, shadow-md)
- Colors: Soft pastels untuk accent

## Browser Support

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile browsers (iOS Safari, Chrome Android)

## License

Free to use for educational purposes.
