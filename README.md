# HermesPatch

`v4.3` · `FINAL` · `Python 3` · `Termux` · `React Native Hermes` · `ID / EN`

**HermesPatch by GsmXteaM** — script Python untuk Termux yang mem-patch
gerbang premium aplikasi React Native berbasis Hermes bytecode
(`index.android.bundle`): keyword boolean/numerik/tracker diberi skor dari
database bawaan + `keywords.json` custom, setiap patch diverifikasi dengan
re-disassemble, file asli tidak pernah ditimpa, dan setiap proses
menghasilkan laporan JSON + HTML.

> **Rilis final v4.3.** Terbukti di perangkat nyata Samsung SM-X115.
> Riwayat versi ada di [CHANGELOG.md](CHANGELOG.md#v43).

---

## Kunci izin

HermesPatch memerlukan kunci izin dari GsmXteaM. Saat pertama dijalankan,
script menampilkan ID perangkat `HMP-XXXX-XXXX-XXXX` dan menu
WhatsApp / Telegram / masukkan kunci. Kunci valid tersimpan di perangkat
dan tidak diminta lagi pada run berikutnya.

## Fitur

- Patch bundle Hermes `.apk` / `.apks` / `.xapk` / `.apkm` (merge split
  otomatis), tanda tangan APK otomatis tanpa `.idsig`.
- Database 289 keyword bawaan (true/false/tracker/number) + keyword custom
  lewat `keywords.json`, preset reverse engineering, scan keyword
  mencurigakan di bundle target.
- Patch string/URL endpoint dengan skor gerbang premium, deteksi pengunci
  server-side.
- Verifikasi re-disassemble setiap patch, laporan JSON + HTML berwarna.
- Bahasa Indonesia / English sinkron, menu berwarna tanpa jejak riwayat.

## Cara pakai

```bash
python3 HermesPatch.py
```

atau CLI:

```bash
python3 HermesPatch.py -f target.apk -a patch
python3 HermesPatch.py --help
```

## Unduh

Rilis terbaru: https://github.com/GsmXteaM77/HermesPatch/releases/latest

Landing page: https://gsmxteam77.github.io/HermesPatch/

---

KernelSU Samsung terbaru: `samsung-v2.12` —
https://github.com/GsmXteaM77/KernelSU/releases
