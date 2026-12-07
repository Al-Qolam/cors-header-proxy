# cors-header-proxy

Cloudflare Worker kecil yang meneruskan permintaan ke API pihak ketiga yang **tidak** mengirim header CORS, lalu menambahkan `Access-Control-Allow-Origin` di jawabannya. Dipakai supaya halaman web bisa `fetch` API tersebut dari browser tanpa memaksa server asal diubah.

## Tujuan repo

Satu Worker contoh: reverse proxy CORS untuk API yang tidak bisa diubah. Endpoint proxy ada di `/corsproxy/?apiurl=<url>`; metode `GET`, `HEAD`, `POST`, dan `OPTIONS` (preflight) diteruskan, jawaban diberi header CORS `Allow-Origin: *`, `Allow-Methods: GET,HEAD,POST,OPTIONS`, `Max-Age: 86400`. Halaman akar menampilkan demo: panggilan tanpa proxy (gagal karena CORS), dengan proxy (berhasil), dan POST dengan preflight.

Default branch: `main`.

## Pemilik

- **Organisasi:** Al-Qolam / Nafi Group
- **Pemilik produk:** **Ibrahim Nurul Huda (`@herbras`)** — pemilik akun Cloudflare `Nafigroup0`.
- **Pelacakan kerja:** Multica workspace `nafis-group`.

## Stack & cara menjalankan

| Lapisan | Nilai |
|---|---|
| Runtime | Cloudflare Workers (V8 isolate), `compatibility_date` `2025-04-03`, observability aktif |
| Bahasa | TypeScript 5.5, satu berkas `src/index.ts` |
| Alat | Wrangler 4.7+, Vitest 3 dengan `@cloudflare/vitest-pool-workers` |
| Nama Worker | `cors-header-proxy` (`wrangler.jsonc`) |

```bash
npm install
npm run dev      # wrangler dev — Worker lokal, biasanya http://localhost:8787
npm run test     # vitest (pool workerd)
npm run cf-typegen   # segarkan worker-configuration.d.ts setelah binding berubah
```

Buka `/` untuk halaman demo, atau panggil `/corsproxy/?apiurl=https%3A%2F%2F…`.

## Cara deploy

```bash
npm run deploy   # wrangler deploy
```

Membutuhkan sesi `wrangler login` atau `CLOUDFLARE_API_TOKEN` dengan izin **Workers Scripts: Edit** pada akun `Nafigroup0`. Worker ini tidak punya route/DNS tetap — aksesnya lewat `*.workers.dev` atau route yang dipasang manual. Tidak ada deploy produksi tanpa izin pemilik produk.

## Tautan handbook

- [Founderplus Product & Tech Handbook](https://handbook.founderplus.app/) — cara kerja produk & engineering Nafi Group
- [Panduan Kontribusi Al-Qolam (`CONTRIBUTING.md`)](https://github.com/Al-Qolam/.github/blob/main/CONTRIBUTING.md) — aturan wajib kontributor & agent
- [Nafi Infra (`Al-Qolam/nafi-infra`)](https://github.com/Al-Qolam/nafi-infra) — infrastruktur bersama dan kokpit
- [Dokumentasi Cloudflare Workers](https://developers.cloudflare.com/workers/) — referensi runtime, Wrangler, dan Vitest pool

## Catatan

Repo `Al-Qolam/cors-header-proxed` berisi kode yang identik dengan repo ini (hanya nama paket dan nama Worker yang berbeda) — lihat NAFI-42.
