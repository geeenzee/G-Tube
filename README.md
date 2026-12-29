# G Tube

Patcher Android ringan untuk **YouTube, YouTube Music, dan Reddit** dengan
identitas **G**: logo aurora, nama dan ikon bawaan G Tube untuk YouTube hasil
patch, dan **SponsorBlock mati secara bawaan** (bisa dihidupkan sendiri di
pengaturan aplikasi hasil patch kalau mau).

G Tube mem-patch aplikasi langsung di HP kamu, di level bytecode — data kamu
tidak dikirim ke mana-mana. Hasilnya aplikasi yang sama seperti yang kamu
kenal, tapi lebih bersih: tanpa iklan dan tanpa dark pattern yang mengganggu.

## Download

Download APK terbaru di halaman **[Releases](../../releases)** repo ini.

- **2.0.12 (terbaru):** `G-Tube-2.0.12.apk`
- Bundle patch-nya sudah termasuk di dalam APK, jadi tidak perlu download
  file patch terpisah untuk mulai.

## Cara pakai

1. Install G Tube dari halaman Releases.
2. Buka G Tube, pilih aplikasi yang mau di-patch: **YouTube**,
   **YouTube Music**, atau **Reddit**.
3. Pilih mode:
   - **Simple mode** — sekali tap **Patch**, G Tube yang mengurus sisanya
     dengan pengaturan bawaan yang masuk akal. Tanpa konfigurasi.
   - **Expert mode** — kontrol penuh, pilih sendiri patch mana saja yang
     mau dipakai.
4. Install aplikasi hasil patch-nya, selesai. Update berikutnya tinggal
   patch ulang dari G Tube.

Catatan: kalau kamu pakai Private DNS pemblokir iklan dan video terasa
lambat dimuat, lihat **Settings → About → Help → Private DNS** di aplikasi.

## Tentang bundle patch

Patch yang dipakai G Tube dikembangkan di repo pendamping
[G-Tube-Patches](https://github.com/geeenzee/G-Tube-Patches) — 332 patch untuk
YouTube, YouTube Music, dan Reddit, tersinkron otomatis dari upstream dengan
delta khas G (SponsorBlock mati bawaan, branding G Tube, vendor `app.gtube`).

Sejak 2.0.12, G Tube berpasangan dengan **G MicroG** (`app.gtube.android.gms`),
MicroG fork kita sendiri. Kalau MicroG belum terpasang, aplikasi hasil patch
langsung mengarahkan download ke
[G MicroG 8.0.1](https://github.com/geeenzee/G-Tube/releases/download/g-microg-8.0.1/G-MicroG-8.0.1.apk).
Install G MicroG, login akun Google di dalamnya, lalu patch dari G Tube.

## Kredit & lisensi

G Tube adalah rebrand untuk pemakaian pribadi dari
[Morphe Manager](https://github.com/MorpheApp) — patcher yang sama, dengan
identitas G. Terima kasih kepada proyek Morphe dan para kontributornya, serta
proyek [ReVanced](https://github.com/ReVanced) yang menjadi fondasi awalnya.

Lisensi GPL-3.0 — lihat [LICENSE](LICENSE). G Tube tidak berafiliasi dengan
YouTube, Google, Reddit, atau Morphe.
