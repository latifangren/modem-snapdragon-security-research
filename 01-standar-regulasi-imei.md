# 01 — Standar Regulasi IMEI & Spesifikasi Jaringan Seluler

## Ringkasan

Bagian ini menjawab satu pertanyaan dasar: **kenapa IMEI tidak boleh
diubah, dan siapa yang menegakkannya?**

- **3GPP TS 22.016** — persyaratan dasar IMEI, termasuk kewajiban
  IMEI tidak dapat diubah pascaproduksi.
- **3GPP TS 23.003** — format penomoran, TAC, struktur IMEI/IMEISV.
- **3GPP TS 23.401, Clause 5.3.2.1** — prosedur E-UTRAN Initial Attach;
  pengecekan IMEI ke EIR bersifat **opsional** di sisi jaringan.
  Artinya: autentikasi layanan (IMSI) dan pengecekan perangkat (IMEI)
  adalah dua hal yang berbeda.
- **GSMA** — TS.06 IMEI Allocation & IMEI Security Technical Design
  Principles v4.0 (portal GSMA kena 403 dari VM saat dicek 30 Nov 2026;
  dokumennya kemungkinan butuh akses anggota).
- **ITU-T** — laporan teknis validasi IMEI, whitelist/blacklist, EIR.
- **Indonesia — Permenkominfo No. 1/2020** — pengendalian IMEI berbasis
  CEIR (whitelist). Portal JDIH dan IMEI Kemenperin timeout dari VM
  saat dicek; keduanya portal resmi yang masih aktif secara umum.

## Referensi

| Referensi | Status 30 Nov 2026 | Tautan |
| :--- | :--- | :--- |
| 3GPP TS 22.016 | OK (200) | https://www.3gpp.org/ftp/Specs/archive/22_series/22.016/ |
| 3GPP TS 23.003 | OK (200) | https://www.3gpp.org/ftp/Specs/archive/23_series/23.003/ |
| 3GPP TS 23.401 | OK (200) | https://www.3gpp.org/ftp/Specs/archive/23_series/23.401/ |
| GSMA Security | 403 (bot-wall) | https://www.gsma.com/security/ |
| ITU-T Portal | OK (200) | https://www.itu.int/en/ITU-T/Pages/default.aspx |
| JDIH Kominfo | TIMEOUT | https://jdih.kominfo.go.id/ |
| IMEI Kemenperin | TIMEOUT | https://imei.kemenperin.go.id/ |

## Relevansi ke BFR / ModemCaps

Ini adalah **batas desain**, bukan sekadar bacaan latar:

- IMEI disimpan di EFS dan diproteksi sampai level hardware (QFPROM,
  lihat Bagian 02). BFR Phase 0 sengaja **read-only** — dump 11 file
  EFS, nol write modem.
- Pembedaan IMSI vs IMEI penting saat membaca log attach / EIR:
  perangkat bisa lolos autentikasi SIM tapi tetap diblokir CEIR.
- Kalau ada yang mengusulkan fitur "ganti IMEI" di BFR, jawabannya
  sudah ada di TS 22.016 + Permenkominfo 1/2020: di luar scope.

## Yang perlu dibaca dulu

1. TS 22.016 (pendek, normatif) — dasar aturan IMEI.
2. TS 23.401 §5.3.2.1 — alur attach + kapan EIR dicek.
3. TS 23.003 — kalau perlu parsing TAC / struktur IMEI.
