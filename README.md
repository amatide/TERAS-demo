# TERAS Demo — Tertib Registrasi Administrasi Surat

Demo publik **TERAS**, aplikasi penomoran dan registrasi surat untuk puskesmas.
Versi produksi dipakai petugas untuk menerbitkan nomor surat berurutan otomatis,
memantau riwayat surat, membuat laporan, dan memverifikasi keaslian nomor surat
oleh publik.

**Coba langsung:** https://demo-teras.pages.dev

## 🎬 Video Demo

<video src="https://github.com/amatide/TERAS-demo/raw/main/teras-demo.mp4" controls width="720"></video>

▶️ [Tonton video demo (39 detik)](https://github.com/amatide/TERAS-demo/blob/main/teras-demo.mp4) —
alur login, input surat dengan nomor otomatis, monitoring, verifikasi QR,
dan laporan. Semua data di video adalah data contoh fiktif.

## Akun Demo

| Peran   | Username | Password   |
|---------|----------|------------|
| Petugas | `demo`   | `demo123`  |
| Admin   | `admin`  | `admin123` |

> Mode demo: semua nama dan data **fiktif/contoh**. Data tersimpan hanya di
> `localStorage` browser pengunjung dan bisa direset lewat tombol
> **Reset Data Demo**. Tidak ada data surat asli di repo maupun demo ini.

## Fitur

- **Beranda publik** — statistik surat tahun berjalan, bulan ini, akumulasi,
  dan grafik surat per bulan.
- **Input surat** — nomor urut otomatis lintas kategori per bulan
  (format `KATEGORI/NNN/BULAN-ROMAWI/TAHUN`), pratinjau nomor realtime,
  nama penerima huruf kapital otomatis, chip wilayah, peringatan dobel.
  Kategori: SKS, SKD, CATIN, RUJUKAN, LAINNYA.
- **Monitoring** — pencarian instan, filter kategori/bulan/status,
  klik baris untuk detail, pembatalan surat.
- **Laporan** — rekap per kategori dan per bulan, unduh CSV, cetak/PDF.
- **Verifikasi publik** — cek keaslian nomor surat / token tanpa login.
- **Route bersih** — `/beranda`, `/input`, `/monitoring`, `/laporan`,
  `/verifikasi`, `/login`, `/dashboard`, `/panduan`, `/profil`;
  alamat browser ikut berubah saat berpindah menu.
- **Responsif** — nyaman di HP dengan bottom navigation.

## Arsitektur

### Versi produksi

```
Petugas / publik
      │
      ▼
Cloudflare Pages (pembungkus + route + SEO)
      │
      ▼
Google Apps Script (web app: UI + logika server)
      │
      ▼
Google Sheets (database: registry nomor, verifikasi, audit log)
```

- **Google Apps Script** — satu deployment web app melayani UI dan API;
  nomor urut diterbitkan server-side dengan lock agar tidak dobel,
  hasil monitoring/autocomplete dibaca dari indeks registry ter-cache
  (CacheService) supaya tetap cepat di ribuan baris.
- **Google Sheets** — sheet bulanan + `NUMBER_REGISTRY`, `VERIFICATION`,
  dan `AUDIT_LOG` sebagai database yang mudah diaudit petugas.
- **Cloudflare Pages** — domain resmi, route halaman awal, redirect,
  dan SEO (robots.txt, sitemap.xml, Open Graph).

### Repo demo ini

Situs statis murni tanpa build step (`index.html` satu file + `_redirects`),
di-deploy ke Cloudflare Pages. Tampilannya memakai frontend asli TERAS
(HTML/CSS/JS yang sama dengan produksi); panggilan server Apps Script
diganti mock di browser dengan data contoh yang di-seed 60 surat fiktif
Januari–Desember 2026, tersimpan di `localStorage` pengunjung.

## Menjalankan Lokal

```bash
python3 -m http.server 8000
# buka http://localhost:8000
```

Route seperti `/input` bekerja penuh di Cloudflare Pages (lewat `_redirects`);
di server lokal sederhana, buka dari `/` lalu navigasi lewat menu.

## Catatan

- Demo ini memakai tampilan asli TERAS dengan backend mock untuk portofolio,
  bukan sistem produksi; tidak terhubung ke database surat asli.
- Jangan masukkan data pribadi asli ke demo — data hanya tersimpan lokal
  di browser Anda.
