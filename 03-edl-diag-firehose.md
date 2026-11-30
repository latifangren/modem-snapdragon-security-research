# 03 — Jalur Low-Level: EDL 9008, Firehose VIP & Protokol Diag

## Ringkasan

Tiga jalur low-level yang berbeda — jangan dicampur:

- **EDL 9008 (Emergency Download Mode)** — mode darurat di PBL.
  Protokol **Sahara** (handshake + upload programmer), lalu
  **Firehose** (baca/tulis flash). Programmer Firehose (`.mbn`/`.elf`)
  harus ditandatangani sesuai OEM — di sinilah **VIP (Validated
  Image Programming)** masuk: Firehose modern membawa tabel digest
  SHA-256 yang ditandatangani OEM (lihat `bkerler/edl` Issue #439).
- **`bkerler/edl`** — client EDL open-source (Python): Sahara,
  Firehose, VIP, Streaming, Diag. **`bkerler/Loaders`** — arsip
  referensi Firehose programmer (koleksi binary, bukan untuk
  dipakai buta — harus cocok dengan SoC + OEM).
- **`linux-msm/qdl`** — tool resmi Qualcomm Download yang ringan,
  untuk Linux (Sahara/Firehose, C).
- **Protokol Diag (QRTR service 4097 di BFR)** — jalur yang dipakai
  BFR Phase 0. Bukan EDL: Diag berjalan saat Android hidup, lewat
  QRTR/QMI, untuk log radio + akses EFS/NV.
- **`fgsect/scat`** — analisis frame signaling 2G–5G/NAS dari Diag
  (Qualcomm, Exynos, MediaTek).
- **`P1sec/QCSuper`** — capture trafik radio mentah dari Diag ke
  PCAP/Wireshark.
- **`mobile-insight/mobileinsight-mobile`** — analisis pesan RRC/NAS/
  EMM langsung dari Diag di Android.

## Referensi

| Proyek | Bahasa | Status 30 Nov 2026 | Tautan |
| :--- | :--- | :--- | :--- |
| `bkerler/edl` | Python | OK (200) | https://github.com/bkerler/edl |
| `bkerler/edl` Issue #439 (VIP) | Diskusi | OK (200) | https://github.com/bkerler/edl/issues/439 |
| `bkerler/Loaders` | Binary | OK (200) | https://github.com/bkerler/Loaders |
| `linux-msm/qdl` | C | OK (200) | https://github.com/linux-msm/qdl |
| `fgsect/scat` | Python | OK (200) | https://github.com/fgsect/scat |
| `P1sec/QCSuper` | Python | OK (200) | https://github.com/P1sec/QCSuper |
| `mobile-insight/mobileinsight-mobile` | C++/Python | OK (200) | https://github.com/mobile-insight/mobileinsight-mobile |

## Relevansi ke BFR / ModemCaps

- **Ini jalur BFR.** Transport Diag QRTR (service 4097) di
  `internal/modem/qualcomm_qrtr.go` adalah implementasi dari
  protokol yang didokumentasikan tool-tool di atas.
- EDL/Firehose **bukan** jalur BFR — dicatat di sini sebagai
  referensi arsitektur + pemulihan darurat, bukan sebagai fitur
  yang akan diimplementasi.
- VIP menjelaskan kenapa "pakai loader sembarangan" tidak jalan
  di perangkat modern: digest table OEM-signed.

## Peringatan

- Firehose loader yang salah SoC/OEM = risiko brick permanen.
- Jangan menjalankan `edl` / `qdl` ke HP harian tanpa backup
  partisi kritis (modemst1/2, fsg, persist) terlebih dahulu.
