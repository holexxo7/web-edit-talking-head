# Web Edit Talking Head — Gratis

Web edit video talking head yang jalan **100% di browser HP**, gratis, tanpa
watermark, tanpa server. Video tidak pernah di-upload ke mana pun — semua
proses terjadi di perangkat pengguna.

## Cara pakai

Buka `index.html` di browser HP (atau host folder ini di GitHub Pages:
Settings → Pages → Deploy from a branch → `main` / root), lalu ikuti
wizard 5 langkah:

1. **Upload** — tap kotak emas, pilih video talking head dari galeri HP
   (MP4/MOV/WebM/MKV), preview langsung tampil.
2. **Pilih Style** — Kinetic, Editorial, Karaoke Emas, atau Minimal.
3. **Motion Text** — Kata Meledak, Karaoke Jalan, Baris Penuh, atau Hook
   Keras, plus saklar: angka besar di layar, b-roll otomatis, potong jeda.
4. **Proses** — tempel naskah narasi, pakai contoh, atau transkripsi suara
   lewat Web Speech API (kalau browser mendukung; kalau tidak, tempel
   naskah manual). AI menyusun caption kata-per-kata, b-roll cutaway per
   kalimat narasi, hook 3 detik, dan angka besar yang terdeteksi dari
   naskah (mis. `Rp17.520`).
5. **Hasil** — preview vertikal 9:16 dengan caption animasi + b-roll,
   lalu **Render & Download** memakai MediaRecorder + canvas
   `captureStream` (MP4 kalau browser mendukung, selain itu WebM),
   tanpa watermark.

Tombol **Next** besar selalu nempel di bawah layar, jadi gampang dijangkau
jempol.

## Catatan jujur

- Transkripsi suara memakai Web Speech API browser (mikrofon), bukan model
  Whisper di server — akurasinya tergantung browser dan kejernihan suara.
  Fallback tempel naskah manual selalu tersedia.
- B-roll adalah cutaway visual yang digambar canvas mengikuti kata kunci
  tiap kalimat (harga, kualitas, keranjang kuning, dll.), bukan footage
  stok dari internet.
- Render berjalan real-time selama durasi video; jangan tutup halaman
  saat render. Suara asli ikut terekam kalau browser mengizinkan
  `video.captureStream()`.

## Kredit tool open-source (GitHub)

Konsep dan alur web ini terinspirasi tool gratis dari GitHub:

- [faster-whisper](https://github.com/SYSTRAN/faster-whisper) — konsep
  transkripsi kata-per-kata.
- [tscaps](https://github.com/francozanardi/tscaps) — caption animasi di
  browser, tanpa upload, tanpa watermark.
- [b-roll-finder](https://github.com/louisedesadeleer/b-roll-finder) —
  b-roll yang mengikuti tiap kalimat narasi.

## File

- `index.html` — seluruh web dalam satu file (HTML + CSS + JS inline),
  siap GitHub Pages.
- `README.md` — file ini.
