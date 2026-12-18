# GamePulse — Panduan Deploy (Fase 11/11)

## Preflight Gate
- Parity fitur: **94.1 / 100** (11/11 *must-have* selesai)
- Kontras WCAG: **0 gagal AA**
- Brand sweep (`G19 Mobile`, `Game Mode Pro`, `Game Booster`): **CLEAN (0 hits)**
- Lint listing Play Store: **PASS (0 error)**
- Iklan & tracker: **0** (100% data tersimpan lokal di perangkat)

## 1. Deploy Cepat ke Vercel / Netlify (dari HP / Termux)
1. Ekstrak `gamepulse-deploy.zip`, lalu upload folder ke GitHub (bisa lewat Spck Editor / Termux Git).
2. Di **Vercel**: Import repo → biarkan Framework Preset = `Other` (`vercel.json` sudah mengarah ke `www/`).
3. Di **Netlify**: Drag & drop folder `www/` di Netlify Drop, atau hubungkan repo dengan Publish directory `www`.
4. Buka URL HTTPS hasil deploy di Chrome Android → menu **⋮ → Tambahkan ke layar utama** (PWA siap dipakai offline).

## 2. Bungkus ke Android APK (Capacitor)
```bash
npm install @capacitor/core @capacitor/cli @capacitor/android
npx cap add android
npx cap sync android
```
Plugin native opsional untuk fitur sistem Android penuh:
- `SYSTEM_ALERT_WINDOW` — overlay HUD mengambang di atas game lain
- `NotificationManager` Policy — Do Not Disturb otomatis
- `WRITE_SETTINGS` — kunci kecerahan layar
- `PackageManager` — deteksi otomatis game terinstal

## 3. Catatan Privasi & Play Store
- Gunakan teks `listing.json` untuk metadata Play Store.
- Karena seluruh data sesi disimpan lokal di perangkat (`localStorage`), deklarasi Data Safety dapat menuliskan **no data collected / shared**.
- Hindari klaim "boost FPS 4x" di screenshot maupun deskripsi agar aman dari kebijakan Play Store.
