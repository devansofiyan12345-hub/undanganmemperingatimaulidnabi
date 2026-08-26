# PRD — Website Undangan Maulid Nabi Muhammad SAW 1448 H

## Problem Statement (asli)
Website undangan Memperingati Maulid Nabi Muhammad SAW 1448 H, dua halaman:
- Halaman 1: Cover masjid + lentera bergantung, teks tengah "UNDANGAN MEMPERINGATI" / "MAULID NABI MUHAMMAD SAW 1448 H & TASYAKUR", tombol "Klik Disini Untuk Selengkapnya".
- Halaman 2: Teks undangan lengkap (Assalamualaikum, pembuka, Tanggal 2 September 2026, Waktu 09.00 s.d. Selesai, Tempat Desa Dukupuntang, penutup Wassalamualaikum) + link Google Maps.

## Keputusan Pengguna
- Nuansa: Elegan gelap (hijau zamrud & emas, lentera bercahaya)
- Musik latar: Ya, tombol on/off (musik generatif Web Audio maqam Hijaz — tanpa file eksternal)
- Tanpa hitung mundur / kalender
- Link Maps spesifik dari user (koordinat -6.768249, 108.411365)

## Arsitektur
- Frontend-only (React 19 + Tailwind + framer-motion + lenis). Backend FastAPI template dibiarkan (health check /api/).
- src/App.js — state halaman (cover/invite) + fase transisi pintu + kontrol musik
- src/components/CoverPage.jsx — hero: lentera SVG bergoyang, bintang, bulan sabit, siluet masjid, reveal teks per-baris, parallax mouse
- src/components/InvitePage.jsx — 3 chapter bernomor (01 Salam & Doa, 02 Waktu & Tempat, 03 Penutup), kartu glassmorphism, tombol Maps, marquee emas
- src/components/Lantern.jsx, MosqueSilhouette.jsx, Marquee.jsx, MusicToggle.jsx, DoorTransition.jsx
- src/lib/musicEngine.js — mesin musik generatif (drone + petik segitiga, skala Hijaz D)

## Terimplementasi (26 Agu 2026)
- Dua halaman sesuai brief + transisi "pintu gerbang" bermotif arabesque
- Musik latar generatif dengan toggle mengambang (mulai otomatis saat undangan dibuka)
- Tombol Google Maps ke lokasi persis dari user
- Marquee editorial lambat, scroll halus Lenis, reveal framer-motion
- Responsif mobile & desktop; seluruh elemen interaktif punya data-testid
- Terverifikasi: screenshot desktop+mobile, klik tombol buka undangan, href Maps, toggle musik

## Backlog
- P0: — (selesai semua)
- P1: Nama tamu via parameter URL (?to=Nama), tombol "Simpan ke Kalender", hitung mundur acara
- P2: Ganti musik generatif dengan rekaman shalawat asli (butuh file/lisensi), galeri foto, amplop digital
