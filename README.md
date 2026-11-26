# E-Arsip — Rilis

Repo ini menyimpan paket rilis **E-Arsip** (aplikasi arsip dokumen sekolah, Laravel)
untuk updater di dalam aplikasi.

- Updater memeriksa rilis terbaru di:
  `https://api.github.com/repos/bg-dw/e-arsip-releases/releases/latest`
- Setiap rilis berisi satu file `e-arsip-vX.Y.Z.zip`: kode aplikasi +
  `vendor/` + aset hasil build (`public/build`) + `version.json`.
- Kode sumber: https://github.com/bg-dw/e-arsip
