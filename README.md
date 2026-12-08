# Portofolio · Cyberpunk Game Edition

Website portofolio pribadi dengan tampilan HUD game cyberpunk. Dibuat untuk tugas Tahap 2: Project Portfolio Bootstrap.

**Link demo:** `https://USERNAME.github.io/NAMA-REPO/`
(ganti `USERNAME` dan `NAMA-REPO` setelah deploy)

## Deskripsi

Satu halaman berisi lima section: Home, Profil, Keahlian, Proyek, dan Kontak. Home dibuat seperti layar judul game, menu berada di bar HUD atas, dan setiap section punya bentuk tampilan sendiri: profil bertab, keahlian berupa gauge melingkar, proyek berupa pemilihan misi, dan kontak berupa slot inventori.

## Teknologi

- HTML5
- CSS3 (custom properties, clip-path, grid/flex, SVG)
- JavaScript (vanilla)
- Bootstrap 5.3 (CDN)
- Google Fonts: Audiowide dan Tomorrow

## Fitur interaktif

1. Boot screen saat halaman dibuka (klik untuk melewati).
2. Menu atas aktif otomatis mengikuti scroll, dengan smooth scroll.
3. Gauge keahlian terisi dan angka naik saat section terlihat.
4. Tab profil: Data Diri dan Personal Branding.
5. Pilih misi di section Proyek untuk menampilkan detail tiap proyek.
6. Tombol ganti mode warna (Kuning / Magenta), tersimpan di browser.
7. Kartu kontak membuka aplikasinya (email, WhatsApp, GitHub, Instagram), dan tombol Salin menyalin isinya ke clipboard.
8. Foto tiap proyek bisa diperbesar (lightbox dengan zoom, geser, dan tombol Esc untuk menutup).

## Struktur file

Semua file berada di satu tempat tanpa folder:

```
index.html
style.css
script.js
README.md
foto.jpg
proyek-1.jpg
proyek-2.jpg
proyek-3.jpg
proyek-4.jpg
```

## Deploy ke GitHub Pages

1. Buat repository baru di GitHub, upload semua file di atas.
2. Buka **Settings → Pages**.
3. Pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Tunggu 1 sampai 2 menit, link demo akan muncul di halaman yang sama.
