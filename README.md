# Bunpou N2 — JLPT N2 この1冊で合格する (No. 1–135)

Aplikasi web (PWA) untuk mempelajari bunpou JLPT N2 dari halaman 160–269.

## Isi aplikasi

- **Hafalan:** bunpou per bagian (10 bunpou per bagian, bagian terakhir berisi 5). Setiap bunpou menampilkan judul dengan furigana, arti dalam bahasa Indonesia, dan 2 contoh kalimat dengan furigana dan terjemahan.
- **Kuis:** latihan soal per bagian, dibuat dari contoh kalimat. Setiap soal menampilkan kalimat (dengan furigana) dan terjemahannya, lalu pilih pola yang tepat. Jawaban benar diberi ✓, jawaban salah diberi ✗.

## Struktur file

- `index.html` — aplikasi (HTML, CSS, JS dalam satu file)
- `bunpou.json` — data bunpou, contoh, terjemahan, dan soal kuis
- `manifest.json`, `icon.svg` — agar bisa di-install di HP
- `sw.js` — service worker (bisa dipakai offline)

## Publikasi ke GitHub Pages

1. Upload semua file di atas ke repo `bunpou-n2`.
2. **Settings → Pages → Deploy from a branch → main / (root) → Save**.
3. Aplikasi terbuka di `https://alditubagus.github.io/bunpou-n2/`.

## Install di HP

- **Android (Chrome):** buka link → ⋮ → *Install app*.
- **iPhone (Safari):** buka link → tombol Share → *Add to Home Screen*.

## Catatan

- Furigana diberikan untuk judul bunpou dan kalimat contoh. Keterangan pola (接続) dan catatan masih mengikuti tulisan asli buku.
- Terjemahan dan arti ditulis dalam bahasa Indonesia sebagai panduan belajar.
