# Portfolio Sir Danial (Danial Hakim)

## Ringkasan
Website portfolio satu halaman untuk Mohamad Danial Hakim ("Sir Danial"), pelajar Pendidikan Teknologi Maklumat UUM.
Klon sebiji unisoc.cc VERSI TERKINI (fail sumber: Downloads\unisoc-upload\index.html, disahkan sama dengan laman live
kecuali baris PWA manifest/service worker milik unisoc.cc yang sengaja tidak disalin).

## Hosting
- Repo: github.com/CW-Fyp/danial-portfolio (public)
- GitHub Pages: https://cw-fyp.github.io/danial-portfolio/ (branch main, folder root)
- Kemas kini: push ke main, Pages bina semula sendiri (~1 minit)

## Fail
- `index.html`: satu fail sahaja (~4 MB). CSS + JS dalam fail. Ditanam sebagai base64:
  - hero: PNG lutsinar yang Emran hantar (latar dibuang), ditukar ke WebP 365x1000
  - potret (kad hubungi + bahagian Story): JPEG 400x400 dari gambar asal
  - lagu: "You Can" oleh Aylex (freetouse.com), MP3 128kbps
- Tiada PHP, tiada SQL.

## Bahagian (ikut unisoc.cc)
Skrin masuk (muzik) · Hero · About · Work & Experience · Story (perkataan berputar, pas pelajar berayun) ·
Highlights (cincin 3D 10 kad + 3 kad kaca) · Milestones (kad bertindan + statistik + pil) ·
Education / kad hubungi / About me · kiub 3D + bulatan peratus · Skills · Hire (spotlight) · Footer

## Keputusan
- Tema: navy #0b1d3a, kuning #f5b800/#ffcf33, putih. Dijana oleh theme.py (peta semua warna CSS).
  Teks atas kuning = navy; teks aksen kecil atas putih = emas gelap #8a6400.
- Tajuk hero "DANIAL HAKIM" (seimbang); "SIR DANIAL" di logo, riben, lencana "SD".
- Nama dipapar tanpa "bin ..."; tiada nombor telefon.
- Nav: "Projects" -> "Highlights", "Wins" -> "Milestones" (Danial tiada projek/anugerah).

## Belum lengkap (perlu sahkan dengan Danial)
- Peratus kemahiran (IT Education 85, IT support 80, Teamwork 90, Communication 85) ialah ANGGARAN.
- Pil "Currently focused on", cip kemahiran, poin kerja: ditulis umum dari maklumat yang ada.
- Tarikh sebenar kerja, maksud "USM", kursus politeknik, tahun SMK.
- Projek, sijil, aktiviti: tiada.
- Subdomain belum dipilih (og:image boleh ditambah bila siap).

## Status
- [x] Dibina dan diuji penuh (desktop 1440x900 + mobile 390x844): muzik, menu, sorotan, kad bertindan, pil,
      count-up, 3 gambar, tiada ralat, tiada skrol mendatar
- [x] Repo GitHub + Pages
- [ ] Subdomain (pilihan: CNAME ke cw-fyp.github.io)
