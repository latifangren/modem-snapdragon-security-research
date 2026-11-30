# Riset: Keamanan Modem, Bootloader, Mainline Linux & Snapdragon

Koleksi riset dokumentasi dari file referensi
`referensi_keamanan_modem_bootloader_mainline_linux_snapdragon.md`
(56 link unik, 7 bagian). Dibangun 30 Nov 2026.

Sumber asli disalin utuh ke `sources/referensi-asli-2026-11-30.md` —
file-file di folder ini adalah versi yang sudah diverifikasi, dikoreksi,
dan diberi konteks kerja, bukan pengganti sumber asli.

## Isi folder

| File | Isi |
| :--- | :--- |
| `INDEX-TERVERIFIKASI.md` | Semua 56 link + status cek 30 Nov 2026 + 4 koreksi |
| `01-standar-regulasi-imei.md` | 3GPP / GSMA / ITU / Permenkominfo — kenapa IMEI dikunci hardware |
| `02-arsitektur-keamanan-qualcomm.md` | Secure Boot, QFPROM, TEE, attestation, AVB, Knox Vault |
| `03-edl-diag-firehose.md` | EDL 9008, Sahara/Firehose, VIP, Diag, QCSuper, scat |
| `04-mainline-linux-modem.md` | remoteproc q6v5, rmtfs, qrtr, pd-mapper, ModemManager, postmarketOS |
| `05-eksploitasi-n-day.md` | CVE modem/ABL/kernel + kasus Xperia XZ2/XZ3 |
| `06-fault-injection.md` | VFI / EMFI, ChipWhisperer, Vlind Glitch, Keyless Entry |
| `07-reverse-engineering-lab.md` | CodeLinaro, Ghidra/Rizin, QEMU Hexagon, Open5GS, srsRAN, Osmocom |
| `papers/` | PDF paper publik yang berhasil diunduh (2 file, 7,7 MB) |
| `sources/` | Salinan file referensi asli |

## Hasil verifikasi 30 Nov 2026 (dari VM ini)

- **42 dari 56 link: HTTP 200** — hidup.
- **1 link mati terkonfirmasi: `docs.kernel.org/driver-api/remoteproc.html` → 404**
  (dicek 2x: HEAD dari VM + `browser.open`). URL benarnya:
  `https://docs.kernel.org/staging/remoteproc.html`
- **3 link: HTTP 403** — Black Hat schedule (US-19 + EU-22) dan GSMA.
  Ini bot-wall, bukan bukti link mati.
- **10 link: timeout / koneksi ditutup dari VM** — CodeLinaro (2),
  GitLab freedesktop (2), GitLab postmarketOS (1), wiki postmarketOS (2),
  Osmocom (1), JDIH Kominfo (1), IMEI Kemenperin (1).
  Timeout lewat proxy VM, **bukan** bukti mati. Cek ulang dari HP/PC.
- Detail per link ada di `INDEX-TERVERIFIKASI.md`.

## 3 entri yang tadinya "cari di arsip" — sekarang ada link pastinya

1. **Black Hat USA 2019, Gong & Pi** — ini QualPwn:
   CVE-2019-10540 (WLAN firmware) + CVE-2019-10538 (kernel).
   Slide PDF sudah diunduh: `papers/BH-USA-2019-Gong-Pi-Exploiting-Qualcomm-WLAN-and-Modem-Over-The-Air.pdf` (62 halaman, 1,8 MB).
2. **Vlind Glitch, Black Hat Europe 2022** — Vicente Arnau & Hector Marco,
   MSM8916/APQ8016. Slide PDF publiknya **belum ketemu** (pola URL
   `i.blackhat.com/eu-22/...` yang ditebak mengembalikan XML error);
   yang tersimpan: halaman sitasi + abstrak di
   `papers/Vlind-Glitch-BH-EU-2022-citation-page.html`.
3. **Keyless Entry: Breaking and Entering eMMC RPMB with EMFI** —
   Fukami & Buurke, arXiv:2511.22340, DOI 10.1145/3643833.3656114.
   PDF sudah diunduh: `papers/Keyless-Entry-RPMB-EMFI-arXiv-2511.22340.pdf`
   (12 halaman, 5,9 MB).
   Koreksi: ini paper **WiSec 2024**, bukan paper Nov 2025 —
   27 Nov 2025 itu tanggal upload ulang ke arXiv.

## Kenapa koleksi ini relevan dengan kerjaanmu

- **BFR-WEBUI-GO / ModemCaps Qualcomm** — Bagian 3 (Diag/QRTR) dan
  Bagian 4 (rmtfs, EFS via QRTR) adalah fondasi langsung dari
  `docs/modemcaps-qualcomm-spec.md` dan Phase 0 (dump read-only 11 file
  EFS, transport diag QRTR service 4097). Bagian 1 menjelaskan kenapa
  IMEI/EFS diproteksi sampai level eFuse — batas yang tidak boleh
  dilewati implementasi BFR.
- **HP kamu: Motorola Edge 70 Fusion** — Snapdragon 7s Gen 3/Gen 4.
  Semua jalur mainline di Bagian 4 berlaku untuk SoC ini secara
  arsitektur; verifikasi runtime tetap butuh HP yang sudah di-root.
- **SM8350 kernel CI** — `qcom_q6v5_mss.c` / `qcom_q6v5_pas.c` di
  Bagian 4 adalah driver yang sama dengan yang dibahas di workflow
  build kernel SM8350.
- **Xperia XZ2/XZ3 (SDM845)** di Bagian 5 adalah studi kasus paling
  dekat dengan pola "downgrade → temp root → ubah flag bootloader":
  CVE-2020-0041 (Binder, temp root) + CVE-2021-1931 (ABL LinuxLoader).

## Cara pakai

1. Mulai dari `INDEX-TERVERIFIKASI.md` kalau mau cek satu link.
2. Baca per bagian (01–07) kalau mau mendalami satu jalur.
3. Paper yang paling padat duluan: BH-USA-2019 (WLAN → modem → kernel),
   lalu Check Point CVE-2020-11292, lalu Keyless Entry (RPMB/EMFI).
4. Kalau nambah referensi baru, taruh di file bagian yang sesuai +
   daftarkan di `INDEX-TERVERIFIKASI.md` dengan tanggal cek.

## Yang belum / watchlist

- **Kaspersky ICS CERT, Black Hat Asia 2026 (21–24 Apr 2026, Singapura):**
  pengumuman soal kerentanan BootROM Qualcomm Snapdragon (keluarga
  MSM/MDM) lewat EDL, akses fisik → kontrol penuh modul modem.
  Saat koleksi ini dibangun, ini masih pengumuman konferensi, bukan
  advisory teknis lengkap. Pantau setelah presentasi.
- **Slide Vlind Glitch (BH EU 2022):** belum ketemu PDF publiknya.
- **CVE-2025-27062 & CVE-2025-47383:** NVD hidup, tapi detail teknis
  publiknya masih minim di file asli — perlu writeup lanjutan kalau ada.
- **GSMA TS.06 / IMEI Security Technical Design Principles v4.0:**
  link portal GSMA kena 403 dari VM; dokumennya sendiri kemungkinan
  butuh akses anggota / unduhan langsung.

## Aturan koleksi

- Hanya paper/repo/dokumen **publik**. Tidak ada dump firmware
  berbayar, loader Firehose privat, atau kredensial di folder ini.
- Link yang gagal dicek dari VM dicatat sebagai "belum terverifikasi
  dari VM", bukan "mati".
- Koreksi dicatat di tempatnya, klaim lama tidak dihapus diam-diam.
