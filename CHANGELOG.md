# Changelog HermesPatch

## v4.3

- Menu kunci izin berwarna keren (gradasi cyan→ungu→pink) tanpa jejak
  riwayat: layar + scrollback dibersihkan di setiap transisi menu kunci.
- Keygen generator persis pola WiFuX: kunci izin offline per perangkat
  `HMP-XXXX-XXXX-XXXX`, verifikasi RSA-2048, kunci tersimpan persisten,
  dashboard menampilkan status lisensi.
- Rilis final terobfuscate, terbukti di Samsung SM-X115.

## v4.0

- Final sebelum keygen: audit menyeluruh, patch bundle Hermes
  `.apk`/`.apks`/`.xapk`/`.apkm`, bahasa ID/EN, verifikasi re-disassemble,
  laporan JSON + HTML, keyword custom + preset RE, scan keyword, patch
  string/URL endpoint, deteksi pengunci server-side, tanda tangan otomatis
  tanpa `.idsig`.
- Terbukti di perangkat: merge split, CaturPremium, ZombiePremium,
  ServerLockPremium, ServerGatePremium.
