# Indeks Terverifikasi — 56 Link

Dicek 30 Nov 2026 dari VM Muse (via proxy). Legenda:

- **OK (200)** — hidup saat dicek.
- **404** — mati terkonfirmasi (dicek 2 cara).
- **403** — bot-wall, bukan bukti mati.
- **TIMEOUT** — gagal dari VM (proxy/lambat), bukan bukti mati.
  Cek ulang dari HP/PC.

## Koreksi terhadap file asli (4 butir)

1. **Remoteproc docs — URL salah.** `docs.kernel.org/driver-api/remoteproc.html`
   → **404** (HEAD + `browser.open`). URL benar:
   `https://docs.kernel.org/staging/remoteproc.html`
2. **Black Hat USA 2019 — bukan sekadar "cari di arsip".**
   Judul lengkap + CVE: QualPwn, CVE-2019-10540 / CVE-2019-10538.
   PDF: `papers/BH-USA-2019-Gong-Pi-Exploiting-Qualcomm-WLAN-and-Modem-Over-The-Air.pdf`
3. **Vlind Glitch — penulis + target terisi.** Vicente Arnau & Hector Marco,
   MSM8916/APQ8016, Black Hat Europe 2022. Slide PDF publik belum ketemu.
4. **Keyless Entry — tahun dikoreksi.** Paper WiSec 2024 (DOI
   10.1145/3643833.3656114), arXiv:2511.22340 di-upload 27 Nov 2025.
   PDF: `papers/Keyless-Entry-RPMB-EMFI-arXiv-2511.22340.pdf`

## 1. Standar Regulasi IMEI & Spesifikasi Jaringan (7 link)

| Referensi | Status | Tautan |
| :--- | :--- | :--- |
| 3GPP TS 22.016 | OK (200) | https://www.3gpp.org/ftp/Specs/archive/22_series/22.016/ |
| 3GPP TS 23.003 | OK (200, via GET) | https://www.3gpp.org/ftp/Specs/archive/23_series/23.003/ |
| 3GPP TS 23.401 | OK (200) | https://www.3gpp.org/ftp/Specs/archive/23_series/23.401/ |
| GSMA Security | 403 (bot-wall) | https://www.gsma.com/security/ |
| ITU-T Portal | OK (200) | https://www.itu.int/en/ITU-T/Pages/default.aspx |
| JDIH Kominfo (Permenkominfo 1/2020) | TIMEOUT (koneksi ditutup) | https://jdih.kominfo.go.id/ |
| IMEI Kemenperin | TIMEOUT (koneksi ditutup) | https://imei.kemenperin.go.id/ |

## 2. Arsitektur Keamanan Qualcomm, Secure Boot, TEE & Attestation (6 link)

| Referensi | Status | Tautan |
| :--- | :--- | :--- |
| Qualcomm Documentation Portal | OK (200) | https://docs.qualcomm.com/ |
| qualcomm/security-profiles | OK (200) | https://github.com/qualcomm/security-profiles |
| Qualcomm Security Bulletins | OK (200) | https://www.qualcomm.com/company/product-security/bulletins |
| AOSP Key & ID Attestation | OK (200) | https://source.android.com/docs/security/features/keystore/attestation |
| AOSP Verified Boot (AVB) | OK (200) | https://source.android.com/docs/security/features/verifiedboot |
| Samsung Knox Documentation | OK (200) | https://docs.samsungknox.com/ |

## 3. Jalur Low-Level: EDL 9008, Firehose VIP & Protokol Diag (7 link)

| Referensi | Status | Tautan |
| :--- | :--- | :--- |
| bkerler/edl | OK (200) | https://github.com/bkerler/edl |
| bkerler/edl Issue #439 (VIP) | OK (200) | https://github.com/bkerler/edl/issues/439 |
| bkerler/Loaders | OK (200) | https://github.com/bkerler/Loaders |
| linux-msm/qdl | OK (200) | https://github.com/linux-msm/qdl |
| fgsect/scat | OK (200) | https://github.com/fgsect/scat |
| P1sec/QCSuper | OK (200) | https://github.com/P1sec/QCSuper |
| mobile-insight/mobileinsight-mobile | OK (200) | https://github.com/mobile-insight/mobileinsight-mobile |

## 4. Linux Kernel Mainline & Stack Modem (12 link)

| Referensi | Status | Tautan |
| :--- | :--- | :--- |
| Linux `qcom_q6v5_mss.c` | OK (200) | https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/drivers/remoteproc/qcom_q6v5_mss.c |
| Linux `qcom_q6v5_pas.c` | OK (200) | https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/drivers/remoteproc/qcom_q6v5_pas.c |
| Kernel Remoteproc Docs | **404 — pakai `https://docs.kernel.org/staging/remoteproc.html`** | https://docs.kernel.org/driver-api/remoteproc.html |
| linux-msm/rmtfs | OK (200) | https://github.com/linux-msm/rmtfs |
| linux-msm/pd-mapper | OK (200) | https://github.com/linux-msm/pd-mapper |
| linux-msm/tqftpserv | OK (200) | https://github.com/linux-msm/tqftpserv |
| linux-msm/qrtr | OK (200) | https://github.com/linux-msm/qrtr |
| linux-msm/pil-squasher | OK (200) | https://github.com/linux-msm/pil-squasher |
| ModemManager | TIMEOUT | https://gitlab.freedesktop.org/mobile-broadband/ModemManager |
| libqmi (`qmicli`) | TIMEOUT | https://gitlab.freedesktop.org/mobile-broadband/libqmi |
| postmarketOS `pmaports` | TIMEOUT | https://gitlab.postmarketos.org/postmarketOS/pmaports |
| Wiki postmarketOS Qualcomm mainlining | TIMEOUT | https://wiki.postmarketos.org/wiki/Qualcomm_mainlining |
| Wiki postmarketOS Modem | TIMEOUT | https://wiki.postmarketos.org/wiki/Modem |

Catatan: bagian 4 di file asli terhitung 12 baris link (wiki dihitung 2 link),
sehingga total keseluruhan tetap 56.

## 5. Riset Eksploitasi N-Day / 0-Day & Kasus Xperia (10 link)

| Referensi | Status | Tautan |
| :--- | :--- | :--- |
| Check Point — Security probe of Qualcomm MSM (CVE-2020-11292) | OK (200) | https://research.checkpoint.com/2021/security-probe-of-qualcomm-msm/ |
| NVD CVE-2020-11292 | OK (200) | https://nvd.nist.gov/vuln/detail/CVE-2020-11292 |
| NVD CVE-2025-27062 | OK (200) | https://nvd.nist.gov/vuln/detail/CVE-2025-27062 |
| NVD CVE-2025-47383 | OK (200) | https://nvd.nist.gov/vuln/detail/CVE-2025-47383 |
| Black Hat USA 2019 schedule | 403 (bot-wall) | https://www.blackhat.com/us-19/briefings/schedule/ |
| Bits, Please! (Gal Beniamini) | OK (200) | https://bits-please.blogspot.com/ |
| Google Project Zero | OK (200) | https://googleprojectzero.blogspot.com/ |
| NVD CVE-2020-0041 (Binder, tama-mroot) | OK (200) | https://nvd.nist.gov/vuln/detail/CVE-2020-0041 |
| NVD CVE-2021-1931 (ABL LinuxLoader) | OK (200) | https://nvd.nist.gov/vuln/detail/CVE-2021-1931 |
| Qualcomm ABL Source (CodeLinaro) | TIMEOUT | https://git.codelinaro.org/clo/la/abl/tianocore/edk2 |
| munjeni/newflasher | OK (200) | https://github.com/munjeni/newflasher |

## 6. Serangan Fisik Hardware — Fault Injection (3 link + 2 terisi)

| Referensi | Status | Tautan |
| :--- | :--- | :--- |
| ChipWhisperer (newaetech) | OK (200) | https://github.com/newaetech/chipwhisperer |
| Black Hat Europe 2022 schedule (Vlind Glitch) | 403 (bot-wall) | https://www.blackhat.com/eu-22/briefings/schedule/ |
| arXiv cs.CR recent (Keyless Entry) | OK (200) | https://arxiv.org/list/cs.CR/recent |
| **Tambahan terverifikasi:** Vlind Glitch — sitasi + abstrak | OK (via search) | https://citation.thinkst.com/talk/83579 |
| **Tambahan terverifikasi:** Keyless Entry — arXiv:2511.22340 | OK (200) | https://arxiv.org/abs/2511.22340 |
| **Tambahan terverifikasi:** Keyless Entry — PDF | OK (200, diunduh) | https://arxiv.org/pdf/2511.22340.pdf |

## 7. Referensi Tambahan: Source, RE & Lab Jaringan (9 link)

| Referensi | Status | Tautan |
| :--- | :--- | :--- |
| CodeLinaro (CLO) | TIMEOUT | https://git.codelinaro.org/clo/la |
| quic (Qualcomm Innovation Center) | OK (200) | https://github.com/quic |
| Ghidra | OK (200) | https://github.com/NationalSecurityAgency/ghidra |
| Rizin | OK (200) | https://github.com/rizinorg/rizin |
| QEMU (Hexagon target) | OK (200) | https://github.com/qemu/qemu |
| Binwalk | OK (200) | https://github.com/ReFirmLabs/binwalk |
| Open5GS | OK (200) | https://github.com/open5gs/open5gs |
| srsRAN Project | OK (200) | https://github.com/srsran/srsRAN_Project |
| Osmocom | TIMEOUT | https://osmocom.org/ |

## Rekap

- Total link unik di file asli: **56**
- OK (200): **42**
- 404 terkonfirmasi: **1** (remoteproc, sudah ada penggantinya)
- 403 bot-wall: **3** (BH US-19, BH EU-22, GSMA)
- TIMEOUT dari VM: **10**
- Link tambahan terverifikasi saat pembangunan koleksi: **3**
  (BH-19 PDF, Keyless Entry abs + PDF, Vlind sitasi)
