# Sunat Amanah — Contoh Website Praktik Sunat

Website contoh (landing page) untuk dipublikasikan ke perawat/praktik sunat sebagai
gambaran desain, terinspirasi dari struktur situs sejenis (mis. sunatjenu.com) tapi
dengan konten, palet warna, dan tata letak sendiri. Dibangun murni dengan
**HTML + CSS + JavaScript** (tanpa framework/build step) sehingga bisa langsung
di-deploy gratis ke **Vercel** dan mendapat domain `namaproyek.vercel.app`.

## Struktur folder

```
tpm_web/
├─ index.html        halaman utama (satu halaman, semua section)
├─ css/style.css      seluruh styling
├─ js/script.js        menu mobile, accordion FAQ, scroll-reveal, dll
├─ vercel.json         konfigurasi header & clean URL untuk Vercel
├─ package.json        skrip opsional untuk preview lokal
└─ README.md
```

## Menjalankan di lokal

Tidak wajib install apa pun, cukup buka `index.html` langsung di browser.
Kalau ingin server lokal (disarankan agar path CSS/JS konsisten):

```bash
npx serve .
# lalu buka http://localhost:3000
```

## Deploy ke Vercel (dapat subdomain *.vercel.app)

**Opsi A — via Vercel CLI (paling cepat, tanpa GitHub):**

```bash
npm i -g vercel
cd tpm_web
vercel            # ikuti prompt, pilih "Link to existing project? No"
vercel --prod     # deploy ke production, dapat URL xxxx.vercel.app
```

**Opsi B — via GitHub + dashboard Vercel:**

1. Push folder ini ke repo GitHub baru.
2. Buka [vercel.com/new](https://vercel.com/new), import repo tersebut.
3. Framework preset pilih **Other** (situs statis) — tidak perlu build command.
4. Klik **Deploy**. Situs otomatis online di `namaproyek.vercel.app`.
5. Domain kustom (opsional) bisa ditambahkan lewat tab **Domains** di project
   settings jika praktik sudah punya domain sendiri.

## Konten yang WAJIB diganti sebelum dipublikasikan ke klien asli

Semua data di bawah ini masih **contoh/placeholder** — cari lewat Ctrl+F di
`index.html`:

- **Nomor WhatsApp**: ganti semua `6281234567890` (format `62` + nomor tanpa 0
  di depan) di tombol WA dan tautan `wa.me`.
- **Nama praktik & logo**: ganti teks "Sunat Amanah" dan warna brand di
  `css/style.css` (variabel `--primary`, `--accent` di bagian atas file).
- **Alamat, jam praktik, email**: pada section `#kontak` dan footer.
- **Isi paket**: pada section `#paket-layanan` — sesuaikan dengan layanan yang
  benar-benar tersedia. Section ini sengaja tidak mencantumkan nominal harga
  (lihat catatan di bawah) karena biaya cenderung sering berubah.
- **Testimoni**: pada section `#testimoni` — ganti dengan ulasan asli pasien
  (dengan izin), atau hapus sampai ada ulasan nyata.
- **Peta lokasi**: kartu `.map-card` pada section kontak saat ini berupa
  placeholder — ganti dengan `<iframe>` embed Google Maps sesuai alamat asli.
- **Media sosial**: tautan `href="#"` pada ikon Instagram/TikTok/Facebook di
  footer dan section kontak.

## Kenapa tidak ada nominal harga

Section `#paket-layanan` menampilkan perbandingan isi tiap paket (metode,
kelengkapan, jumlah kontrol) tanpa mencantumkan angka Rp — karena biaya
cenderung sering berubah dan gampang kedaluwarsa di halaman statis. Setiap
kartu paket mengarahkan pengunjung menanyakan biaya terkini langsung lewat
tombol WhatsApp.

## Catatan desain

- Palet warna: hijau-teal (`--primary`) untuk kesan medis & tepercaya, oranye
  hangat (`--accent`) untuk kesan ramah anak dan ajakan bertindak (CTA).
- Tipografi: **Manrope** (judul), **Karla** (isi), **IBM Plex Mono** (angka —
  statistik) via Google Fonts.
- Semua ikon berupa SVG inline (tanpa dependensi gambar eksternal) agar situs
  ringan dan cepat dimuat.
- Responsif penuh untuk mobile, tablet, dan desktop.
