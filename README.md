# OpenCode Gateway Lab

Snapshot source gateway OpenAI-compatible dan dashboard untuk investigasi interoperabilitas OpenCode Android versus gateway VPS. **HTTP 429 belum terselesaikan; repository ini bukan klaim akses unlimited atau bypass kuota.**

## Isi

- Source Go + WebUI dari [jasonxu114514/opencode2api](https://github.com/jasonxu114514/opencode2api), baseline `2e938ef0e3d030ceee7036a4cec8ee44d859d959`, dengan perubahan lokal eksperimental.
- Dockerfile kompatibel legacy Docker builder, saat ini ditujukan untuk Linux amd64.
- Penerimaan source IPv6 terdelegasi sampai /80; ini tidak mengubah /80 menjadi banyak /64. Source AWS dan egress tunnel WARP adalah ruang alamat berbeda.
- Perubahan lifecycle perangkat WARP dan cooldown lokal 5 menit. Efektivitasnya terhadap 429 **tidak terbukti**; cleanup dan replacement berjalan asynchronous, bukan urutan delete-then-register yang terjamin.
- Catatan diagnosis di [docs/INVESTIGATION.md](docs/INVESTIGATION.md).

## Menjalankan lokal

Butuh Docker + Compose pada Linux amd64. Konfigurasi awal tidak mengaktifkan WARP atau request anonim. Gunakan key provider yang sah dan patuhi batas layanan.

```sh
cp config.public.example.json config.json
chmod 600 config.json
# Edit config.json: ganti kedua credential lokal dan isi zen_keys/go_keys bila diperlukan.
docker compose up -d --build
curl --fail http://127.0.0.1:8080/healthz
```

Dashboard: `http://127.0.0.1:8081`. API: `http://127.0.0.1:8080/v1`. Masukkan credential lokal yang sudah diganti. Compose memakai host networking, tetapi API/dashboard di contoh terikat ke loopback. Gunakan SSH tunnel atau reverse proxy HTTPS dengan autentikasi untuk akses remote; jangan mengirim credential lewat HTTP publik.

Konfigurasi disimpan pada named volume saat startup pertama. Perubahan seed `config.json` tidak otomatis menimpa konfigurasi volume yang sudah ada. Kelola konfigurasi aktif melalui dashboard atau prosedur maintenance terkontrol; jangan menghapus volume yang berisi state penting.

## Build dan pemeriksaan tanpa inference

```sh
go test ./...
go vet ./...
go build ./cmd/opencode2api
```

Pemeriksaan Go tidak membuktikan inference upstream berhasil. Snapshot tidak menyertakan APK, capture runtime HP, private config, token, proxy credential, log produksi, atau riwayat Git upstream. File `config.json` dan `.env` dikecualikan dari Git.

## Status investigasi

- Gateway pernah menghasilkan 429 `FreeUsageLimitError` pada beberapa egress.
- Pengguna melaporkan aplikasi HP berfungsi tanpa login/key manual, sedangkan seluruh model yang dicoba di dashboard menerima 429.
- Laporan eksternal merekonstruksi request engine 2.0.20, tetapi bukan capture runtime HP.
- Pemetaan URL `/zen` ke header 1.x di gateway berbeda dari rekonstruksi request HP 2.x. Ini hipotesis kompatibilitas, bukan akar masalah terkonfirmasi.
- Tes request langsung sebelumnya tidak setara dengan request aplikasi karena header publik/sesi tidak lengkap. Tidak ada bukti kuota global habis.

## Lisensi dan provenance

Source turunan tetap GPL-3.0-or-later sesuai upstream; lihat [LICENSE](LICENSE) dan [NOTICE.md](NOTICE.md). Dokumen upstream dipertahankan untuk referensi dan dapat berisi asumsi/fitur yang belum diverifikasi pada snapshot ini. Repository ini bukan produk resmi OpenCode.
