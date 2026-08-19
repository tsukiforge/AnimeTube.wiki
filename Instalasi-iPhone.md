# 📖 Panduan Install di iPhone (iOS)

Tenang, kamu nggak sendiri — banyak yang bingung soal ini. Ringkasnya: **Apple sengaja bikin susah install aplikasi dari luar App Store**. Jadi di iPhone tidak ada istilah "download file lalu pasang" seperti Android. Tapi ada jalan kok, dan panduan ini memandu kamu pelan-pelan.

---

## 🥇 Pilihan Paling Mudah: Pakai Website Saja (Tanpa Install)

Jujur saja, ini rekomendasi pertama kami. **Versi website = versi aplikasi, fiturnya sama persis** — trending, shorts, live, pencarian, mini player, semua ada. Dan tidak perlu ribet urusan install.

Cara "memasangnya" cuma 2 ketukan:

1. Buka **[https://animtubev1.vercel.app](https://animtubev1.vercel.app)** di **Safari**
2. Ketuk tombol **Bagikan** (ikon kotak dengan panah ke atas, di bawah layar)
3. Pilih **"Tambahkan ke Layar Utama"** → ketuk **Tambah**

Selesai! Sekarang ada ikon AnimeTube di homescreen iPhone-mu, lengkap dengan layar penuh dan terasa seperti aplikasi sungguhan — tanpa install, tanpa ribet, tanpa batas 7 hari.

---

## 🥈 Pilihan Kedua: Install Aplikasi Asli (File `.ipa`)

Kalau tetap mau versi aplikasi sungguhan, ini caranya. Butuh: **1 komputer (Windows atau Mac)** + **1 kabel USB**.

### Apa itu file `.ipa`?

Ibarat `.apk`-nya Android, tapi versi iPhone. Setiap rilis baru, file-nya ada di:

> **https://github.com/tsukiforge/AnimeTube/releases** → unduh `animetube-ios.ipa`

### Kenapa tidak bisa langsung ketuk-install seperti APK?

Karena **Apple mewajibkan setiap aplikasi ditandatangani (signed)** oleh akun Apple yang terdaftar. Akun gratis hanya boleh menandatangani maksimal **7 hari** — itu sebabnya ada istilah "expired" yang sering bikin pusing. Tidak ada cara menipunya: kalau tanda tangan habis, aplikasi tidak mau terbuka sampai ditandatangani ulang. Ini kebijakan Apple, bukan bug aplikasi.

### Langkah demi langkah (Windows)

**Sebelum mulai**, siapkan:
- Komputer Windows + aplikasi **[Sideloadly](https://sideloadly.io)** (gratis, resmi untuk sideload)
- Kabel USB + iPhone-mu
- Apple ID (email + password). Kalau Apple ID-mu pakai verifikasi dua langkah (2FA), buat dulu *App-Specific Password* di **[appleid.apple.com](https://appleid.apple.com)** → *Account → Sign-In and Security → App-Specific Passwords* → Generate. Password khusus ini yang dipakai Sideloadly.

**Langkah 1 — Unduh aplikasi**
- Unduh `animetube-ios.ipa` dari halaman [Release](https://github.com/tsukiforge/AnimeTube/releases)
- Unduh dan install **Sideloadly** dari [sideloadly.io](https://sideloadly.io)

**Langkah 2 — Nyalakan Developer Mode di iPhone** (wajib, sekali saja)
- *Pengaturan → Privasi & Keamanan → Developer Mode → ON*
- iPhone akan minta restart — biarkan.

**Langkah 3 — Hubungkan & Sign**
- Colok iPhone ke komputer lewat USB, percayakan komputer saat muncul popup di iPhone
- Buka **Sideloadly**
- Tarik file `animetube-ios.ipa` ke jendela Sideloadly
- Isi **Apple ID** + password (atau App-Specific Password tadi)
- Pilih iPhone kamu di bagian atas
- Klik **Start** dan tunggu sampai muncul tulisan "Done" (± 1–2 menit)

**Langkah 4 — Percayai sertifikat di iPhone** (sekali saja)
- *Pengaturan → Umum → VPN & Manajemen Perangkat*
- Ketuk nama Apple ID-mu → **Percayai** → konfirmasi.

**Langkah 5 — Selesai!** 🎉
- Buka app AnimeTube dari homescreen. Selamat menonton!

### Soal "expired 7 hari" itu gimana?

Ritmenya begini: setelah 7 hari, aplikasi tidak bisa dibuka. Bukan berarti data kamu hilang — cukup **sign ulang**:

1. Colok iPhone ke komputer
2. Buka Sideloadly → tarik file `.ipa` yang sama → **Start**
3. Selesai dalam ±1 menit. History & pengaturan tetap ada.

Tips biar tidak lupa: pasang pengingat di HP, misalnya setiap hari Minggu "re-sign AnimeTube".

### Alternatif: AltStore (sedikit lebih nyaman)

Ganti Sideloadly dengan **[AltStore](https://altstore.io)** (Windows/Mac + PC sekali setup). Bedanya: untuk perpanjang, kamu tinggal buka app **AltStore** di iPhone → ketuk **Refresh All** (bisa lewat WiFi, tanpa kabel). Tetap perlu PC menyala seminggu sekali, tapi tidak perlu repot colok kabel.

---

## 🥉 Pilihan Ketiga: Berlangganan Developer Apple ($99/tahun) — Bebas Ribet

Satu-satunya cara menghilangkan siklus 7 hari: akun **Apple Developer Program** (bayar $99/tahun).

Keuntungannya:
- Aplikasi dipasang lewat **TestFlight** langsung dari HP — tanpa komputer, tanpa kabel
- Berlaku **1 tahun**, bukan 7 hari
- Update otomatis datang sendiri ke HP
- Bonus: aplikasi berpotensi masuk App Store

Kami tidak berafiliasi dengan Apple dan tidak menjual ini — sebutkan saja sebagai info.

---

## 🔧 Troubleshooting Singkat

| Masalah | Solusi |
|---|---|
| "Tidak bisa install" / *unable to install* | Pastikan **Developer Mode** aktif (Langkah 2) dan percayai sertifikat (Langkah 4) |
| App langsung tertutup / tidak mau buka | Sudah lewat 7 hari → sign ulang dengan Sideloadly |
| Sideloadly minta password tapi ditolak | Apple ID kamu 2FA → pakai **App-Specific Password** |
| "No device found" di Sideloadly | Ganti kabel USB (kabel data bukan charger-only), coba port USB lain |
| Mikrofon (voice search) tidak mau jalan | *Pengaturan → Privasi → Mikrofon → izinkan AnimeTube* (Siri & Dikte tetap boleh mati) |

---

*Masih bingung? Buka [FAQ](FAQ) atau hubungi kami lewat [Issues](https://github.com/tsukiforge/AnimeTube/issues).*
