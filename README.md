# Cacing Armageddon — Edisi PWA Offline (GitHub Pages)

Pakej aplikasi web progresif (**PWA**) lengkap untuk permainan **Cacing Armageddon** yang menyokong pemasangan terus ke telefon pintar, mod skrin penuh melintang (*Landscape*), dua D-Pad konsol (`GERAK` & `SASARAN`), serta permainan **100% tanpa internet (Offline)**.

## Kandungan Pakej Fail
- `index.html` — Enjin permainan penuh Cacing Armageddon + pendaftaran PWA & pengunci skrin melintang.
- `manifest.json` — Konfigurasi pemasangan PWA (`"orientation": "landscape"`, `"display": "fullscreen"`).
- `service-worker.js` — Sistem simpanan *cache* supaya permainan terus berfungsi walaupun tiada sambungan internet.
- `icons/` — Ikon aplikasi resolusi tinggi (`192x192`, `512x512`, `maskable`, dan `apple-touch-icon`).

## Cara Muat Naik ke GitHub Pages
1. **Ekstrak (Unzip)** fail `cacing-armageddon-pwa.zip` ini di komputer atau telefon anda.
2. Buat satu repositori baharu (*Public*) di **GitHub**.
3. Muat naik kesemua fail & folder di dalamnya (`index.html`, `manifest.json`, `service-worker.js`, dan folder `icons/`) terus ke bahagian utama (*root*) repositori tersebut.
4. Pergi ke **Settings → Pages** pada repositori anda:
   - Di bawah **Build and deployment → Source**, pilih **Deploy from a branch**.
   - Pilih branch **`main`** dan folder **`/ (root)`**, kemudian klik **Save**.
5. Tunggu kira-kira 1–2 minit dan buka pautan `https://<username>.github.io/<nama-repo>/`.
6. Di telefon pintar:
   - **Android (Chrome / Edge):** Tekan butang hijau **📲 Pasang App** di bucu atas permainan (atau menu pelayar `⋮` → *Install app*).
   - **iPhone / iPad (Safari):** Tekan ikon **Share (Kongsi)** → pilih **Add to Home Screen**.
