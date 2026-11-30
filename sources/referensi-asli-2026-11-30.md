# Referensi Teknis: Keamanan Modem, Bootloader, Mainline Linux & Eksploitasi Snapdragon

Dokumen ini merangkum proyek GitHub, dokumentasi resmi, spesifikasi standar internasional, referensi CVE, serta *toolchain* riset yang dibahas terkait arsitektur keamanan IMEI/EFS Snapdragon modern, operasional modem di Linux mainline (postmarketOS), jalur *low-level* EDL/Diag, hingga celah *runtime* dan *hardware fault injection*.

---

## 1. Standar Regulasi IMEI & Spesifikasi Jaringan Seluler (3GPP / GSMA / Nasional)

Dasar aturan internasional dan protokol jaringan yang menjelaskan mengapa IMEI wajib diproteksi secara permanen di level *hardware*, serta bagaimana mekanisme autentikasi IMSI vs pengecekan EIR bekerja.

| Referensi | Aspek / Cakupan Teknis | Tautan |
| :--- | :--- | :--- |
| **3GPP TS 22.016** | Spesifikasi persyaratan dasar IMEI (termasuk kewajiban tidak dapat diubah pascaproduksi) | [3GPP Archive TS 22.016](https://www.3gpp.org/ftp/Specs/archive/22_series/22.016/) |
| **3GPP TS 23.003** | Format penomoran, TAC, struktur IMEI/IMEISV, dan identitas jaringan seluler | [3GPP Archive TS 23.003](https://www.3gpp.org/ftp/Specs/archive/23_series/23.003/) |
| **3GPP TS 23.401** | Prosedur *E-UTRAN Initial Attach* (Clause 5.3.2.1: cek IMEI ke EIR bersifat opsional) | [3GPP Archive TS 23.401](https://www.3gpp.org/ftp/Specs/archive/23_series/23.401/) |
| **GSMA Security & IMEI** | Portal dokumen GSMA (*TS.06 IMEI Allocation* & *IMEI Security Technical Design Principles v4.0*) | [GSMA Security](https://www.gsma.com/security/) |
| **ITU-T (QTR-RLB-IMEI)** | Portal publikasi ITU-T terkait laporan teknis validasi IMEI, *whitelist/blacklist*, dan EIR | [ITU-T Portal](https://www.itu.int/en/ITU-T/Pages/default.aspx) |
| **Permenkominfo No. 1/2020** | Regulasi pengendalian IMEI berbasis CEIR (*whitelist*) di Indonesia | [JDIH Kominfo](https://jdih.kominfo.go.id/) |
| **Cek IMEI Kemenperin** | Portal pengecekan registrasi IMEI perangkat resmi di Indonesia | [IMEI Kemenperin](https://imei.kemenperin.go.id/) |

---

## 2. Arsitektur Keamanan Qualcomm, Secure Boot, TEE & Attestation

Dokumentasi resmi terkait *Hardware Root of Trust* (PBL, TME, QFPROM eFuse, Anti-Rollback), pemisahan kunci QTI vs `OEM_PK_HASH`, SPU, Knox Vault, dan *Key/ID Attestation* Android.

| Proyek / Dokumentasi | Aspek / Cakupan Teknis | Tautan |
| :--- | :--- | :--- |
| **Qualcomm Documentation Portal** | Dokumen resmi *Enable Secure Boot* (`80-80022-11` / `80-70020-11`), TME, QFPROM, dan *Debug Policy* (`80-70018-11`) | [docs.qualcomm.com](https://docs.qualcomm.com/) |
| **Qualcomm Security Profiles** | Repo GitHub resmi profil keamanan Qualcomm (termasuk model *dual-signing* & isolasi kunci OEM vs QTI) | [github.com/qualcomm/security-profiles](https://github.com/qualcomm/security-profiles) |
| **Qualcomm Security Bulletins** | Buletin keamanan bulanan resmi Qualcomm (daftar CVE modem MPSS, QTEE, ABL, WLAN, dan kernel) | [Qualcomm Security Bulletins](https://www.qualcomm.com/company/product-security/bulletins) |
| **AOSP Key & ID Attestation** | Dokumentasi *hardware-backed attestation* di TEE/StrongBox termasuk `Tag::ATTESTATION_ID_IMEI` (Tag 714) | [source.android.com (Attestation)](https://source.android.com/docs/security/features/keystore/attestation) |
| **AOSP Verified Boot (AVB)** | Arsitektur *chain of trust* Android dan proteksi *rollback index* | [source.android.com (Verified Boot)](https://source.android.com/docs/security/features/verifiedboot) |
| **Samsung Knox Documentation** | Arsitektur Knox Vault, *isolated security co-processor*, bus I2C anti-replay, dan proteksi *tampering* fisik | [docs.samsungknox.com](https://docs.samsungknox.com/) |

---

## 3. Jalur Low-Level: EDL 9008, Firehose VIP & Protokol Diag

Proyek *open-source* untuk analisis protokol Sahara/Firehose (EDL), *Validated Image Programming* (VIP), parsing binary `.mdt`/`.mbn`, hingga pengambilan log radio Diag.

| Proyek GitHub | Bahasa | Aspek / Cakupan Teknis | Tautan |
| :--- | :--- | :--- | :--- |
| **`bkerler/edl`** | Python | Client *open-source* Qualcomm EDL (Sahara, Firehose, VIP, Streaming, Diag) | [github.com/bkerler/edl](https://github.com/bkerler/edl) |
| **`bkerler/edl` (Issue #439)** | Diskusi Teknis | Analisis protokol **Qualcomm VIP** (*OEM-signed SHA-256 Digest Table* pada Firehose modern) | [Issue #439 (VIP)](https://github.com/bkerler/edl/issues/439) |
| **`bkerler/Loaders`** | Koleksi Binary | Arsip referensi berbagai *Firehose programmer* Qualcomm | [github.com/bkerler/Loaders](https://github.com/bkerler/Loaders) |
| **`linux-msm/qdl`** | C | Tool resmi Qualcomm Download (Sahara/Firehose) yang ringan untuk lingkungan Linux | [github.com/linux-msm/qdl](https://github.com/linux-msm/qdl) |
| **`fgsect/scat`** | Python | *Signaling Collection and Analysis Tool* — analisis frame signaling 2G–5G/NAS dari Diag Qualcomm, Exynos, MediaTek | [github.com/fgsect/scat](https://github.com/fgsect/scat) |
| **`P1sec/QCSuper`** | Python | Tool protokol Qualcomm Diag untuk *capture* trafik radio mentah ke format PCAP/Wireshark | [github.com/P1sec/QCSuper](https://github.com/P1sec/QCSuper) |
| **`mobile-insight/mobileinsight-mobile`** | C++ / Python | Analisis pesan protokol seluler (RRC, NAS, EMM) langsung dari antarmuka Diag Qualcomm di Android | [github.com/mobile-insight/mobileinsight-mobile](https://github.com/mobile-insight/mobileinsight-mobile) |

---

## 4. Linux Kernel Mainline & Stack Modem di HP Snapdragon (postmarketOS)

Kode sumber driver kernel Linux dan daemon *userspace* (`linux-msm`) yang menangani *booting* firmware modem Qualcomm, pemanggilan TrustZone/MBA, serta penyajian partisi EFS lewat QMI/QRTR.

| Proyek / Sumber | Peran di Stack Modem Mainline | Tautan |
| :--- | :--- | :--- |
| **Linux `qcom_q6v5_mss.c`** | Driver *remoteproc* kernel mainline untuk *Self-Authenticating Modem Subsystem* (PIL, MBA, SCM ke QTEE) | [qcom_q6v5_mss.c (Torvalds Tree)](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/drivers/remoteproc/qcom_q6v5_mss.c) |
| **Linux `qcom_q6v5_pas.c`** | Driver *Peripheral Authentication Service* (PAS) untuk subsistem Qualcomm modern | [qcom_q6v5_pas.c (Torvalds Tree)](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/drivers/remoteproc/qcom_q6v5_pas.c) |
| **Kernel Remoteproc Docs** | Dokumentasi resmi subsistem `remoteproc` pada Linux Kernel | [docs.kernel.org (Remoteproc)](https://docs.kernel.org/driver-api/remoteproc.html) |
| **`linux-msm/rmtfs`** | Daemon penyaji partisi EFS (`modemst1`, `modemst2`, `fsg`, `fsc`) ke DSP modem (umumnya `-r -P -s`) | [github.com/linux-msm/rmtfs](https://github.com/linux-msm/rmtfs) |
| **`linux-msm/pd-mapper`** | Pemetaan *Protection Domain* untuk layanan subsistem Qualcomm (modem, ADSP, CDSP) | [github.com/linux-msm/pd-mapper](https://github.com/linux-msm/pd-mapper) |
| **`linux-msm/tqftpserv`** | Server TFTP via QRTR untuk melayani file konfigurasi/MCFG modem | [github.com/linux-msm/tqftpserv](https://github.com/linux-msm/tqftpserv) |
| **`linux-msm/qrtr`** | Layanan *userspace* untuk Qualcomm IPC Router (komunikasi AP ↔ Modem) | [github.com/linux-msm/qrtr](https://github.com/linux-msm/qrtr) |
| **`linux-msm/pil-squasher`** | Utilitas menggabungkan file segmen `modem.mdt` + `modem.bXX` menjadi file `.mbn` tunggal | [github.com/linux-msm/pil-squasher](https://github.com/linux-msm/pil-squasher) |
| **ModemManager** | Daemon pengelola modem seluler di Linux mobile (`mmcli`), pembaca properti IMEI/SIM/data | [gitlab.freedesktop.org/mobile-broadband/ModemManager](https://gitlab.freedesktop.org/mobile-broadband/ModemManager) |
| **libqmi (`qmicli`)** | Library & CLI untuk berinteraksi langsung dengan layanan QMI (DMS, NAS, WDS, UIM) | [gitlab.freedesktop.org/mobile-broadband/libqmi](https://gitlab.freedesktop.org/mobile-broadband/libqmi) |
| **postmarketOS `pmaports`** | Paket *porting* perangkat postmarketOS (termasuk konfigurasi firmware, `rmtfs`, dan *issue tracker* modem) | [gitlab.postmarketos.org/postmarketOS/pmaports](https://gitlab.postmarketos.org/postmarketOS/pmaports) |
| **Wiki postmarketOS (Qualcomm)** | Panduan *mainlining* SoC Snapdragon dan arsitektur dukungan modem | [Qualcomm Mainlining](https://wiki.postmarketos.org/wiki/Qualcomm_mainlining) · [Modem Wiki](https://wiki.postmarketos.org/wiki/Modem) |

---

## 5. Riset Eksploitasi N-Day / 0-Day (MPSS, QTEE, ABL, Kernel) & Kasus Xperia

Referensi publik mengenai eksploitasi *runtime* di modem DSP, *bootloader* UEFI ABL, *TrustZone*, serta studi kasus *unlock* varian Jepang pada Sony Xperia XZ2/XZ3 (SDM845).

### A. Eksploitasi Modem (MPSS) & TrustZone (QTEE)

| Referensi / CVE | Ringkasan Teknis | Tautan |
| :--- | :--- | :--- |
| **CVE-2020-11292** *(Check Point Research)* | *Buffer overflow* pada handler QMI voice (`qmi_voicei_srvcc_call_config_req`) untuk *runtime patching* RAM modem MPSS dari Android | [Writeup Check Point](https://research.checkpoint.com/2021/security-probe-of-qualcomm-msm/) · [NVD CVE-2020-11292](https://nvd.nist.gov/vuln/detail/CVE-2020-11292) |
| **CVE-2025-27062** | Kerentanan *memory corruption* / eskalasi hak akses lokal pada penanganan *exception* IPC/modem Qualcomm | [NVD CVE-2025-27062](https://nvd.nist.gov/vuln/detail/CVE-2025-27062) |
| **CVE-2025-47383** | Kerentanan keamanan pada komponen *Data Modem* Qualcomm | [NVD CVE-2025-47383](https://nvd.nist.gov/vuln/detail/CVE-2025-47383) |
| **Black Hat USA 2019** | *Exploiting Qualcomm WLAN and Modem Over-The-Air* (Xiling Gong & Peter Pi — bedah PIL, MBA, `pil_reclaim_mem`, dan MPSS) | Cari judul makalah/slide di arsip [Black Hat USA 2019](https://www.blackhat.com/us-19/briefings/schedule/) |
| **Bits, Please! (Gal Beniamini)** | Seri riset mendalam mengenai arsitektur Qualcomm TrustZone (QSEE/QTEE) dan *Trusted Applications* | [bits-please.blogspot.com](https://bits-please.blogspot.com/) |
| **Google Project Zero** | Kumpulan riset publik mengenai keamanan *baseband* seluler, modem, dan *hardware isolation* | [googleprojectzero.blogspot.com](https://googleprojectzero.blogspot.com/) |

### B. Studi Kasus Sony Xperia XZ2 / XZ3 (SDM845 — Varian Jepang)

| Referensi / Tool | Peran & Penjelasan | Tautan |
| :--- | :--- | :--- |
| **CVE-2020-0041** *(Android Binder)* | Kerentanan kernel Linux yang dimanfaatkan tool *temp root* (`tama-mroot` oleh *j4nn*) untuk mem-backup partisi TA (Trim Area) sebelum UBL | [NVD CVE-2020-0041](https://nvd.nist.gov/vuln/detail/CVE-2020-0041) |
| **CVE-2021-1931** *(Qualcomm ABL)* | Kerentanan *memory corruption* pada `LinuxLoader` UEFI ABL yang dipakai tool `xperable` untuk mengubah `Bootloader unlock allowed: No` → `Yes` | [NVD CVE-2021-1931](https://nvd.nist.gov/vuln/detail/CVE-2021-1931) |
| **Qualcomm ABL Source (CodeLinaro)** | Source code *open-source* `LinuxLoader` (UEFI EDK2) milik Qualcomm — referensi utama memahami *bootloader* AP | [git.codelinaro.org/clo/la/abl/tianocore/edk2](https://git.codelinaro.org/clo/la/abl/tianocore/edk2) |
| **`munjeni/newflasher`** | Tool *flashing* firmware Sony Xperia (kunci untuk *downgrade* firmware ke *security patch* lama yang masih rentan) | [github.com/munjeni/newflasher](https://github.com/munjeni/newflasher) |

---

## 6. Serangan Fisik Hardware (*Fault Injection*: VFI / EMFI)

Referensi riset *hardware glitching* untuk mem-bypass pengecekan tanda tangan BootROM maupun autentikasi penyimpanan RPMB.

| Referensi / Proyek | Aspek / Cakupan Teknis | Tautan |
| :--- | :--- | :--- |
| **ChipWhisperer (`newaetech`)** | *Toolchain* hardware & software *open-source* standar untuk riset *Voltage Fault Injection* (VFI) dan *Side-Channel Analysis* | [github.com/newaetech/chipwhisperer](https://github.com/newaetech/chipwhisperer) |
| **Vlind Glitch (Black Hat EU 2022)** | *A Blind VCC Glitching Technique to Bypass the Secure Boot of the Qualcomm MSM8916 Mobile SoC* (H. Marco & A. Vicent) | Cari di arsip [Black Hat Europe 2022](https://www.blackhat.com/eu-22/briefings/schedule/) |
| **Keyless Entry (arXiv, Nov 2025)** | *Breaking and Entering eMMC RPMB with EMFI* — pembuktian konsep bypass autentikasi RPMB untuk *rollback* firmware | Cari judul *"Keyless Entry: Breaking and Entering eMMC RPMB with EMFI"* di [arXiv cs.CR](https://arxiv.org/list/cs.CR/recent) |

---

## 7. Referensi Tambahan: Source Code Qualcomm, Reverse Engineering & Lab Jaringan Seluler

Daftar tambahan jika ingin mendalami *reverse engineering* firmware Hexagon DSP, membaca kode *open-source* Qualcomm, atau membangun lab simulasi jaringan seluler (termasuk pengujian perilaku EIR/IMSI secara lokal).

| Proyek / Platform | Kategori | Kegunaan Teknis | Tautan |
| :--- | :--- | :--- | :--- |
| **CodeLinaro (CLO)** | Source Resmi | Penerus CodeAurora (CAF) — menyimpan source kernel, ABL, QMI, dan subsistem Android Qualcomm | [git.codelinaro.org/clo/la](https://git.codelinaro.org/clo/la) |
| **Qualcomm Innovation Center (`quic`)** | Source Resmi | Repositori *open-source* resmi Qualcomm (toolchain, dukungan Linux, Hexagon, dll.) | [github.com/quic](https://github.com/quic) |
| **Ghidra** | Reverse Engineering | Disassembler & decompiler *open-source* dari NSA untuk analisis binary ARM64, ELF, dan bootloader | [github.com/NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra) |
| **Rizin** | Reverse Engineering | Framework *reverse engineering* & analisis binary ringan berbasis CLI | [github.com/rizinorg/rizin](https://github.com/rizinorg/rizin) |
| **QEMU (Hexagon Target)** | Emulasi DSP | Emulator *open-source* dengan dukungan arsitektur prosesor **Qualcomm Hexagon DSP** (basis CPU modem MPSS) | [github.com/qemu/qemu](https://github.com/qemu/qemu) |
| **Binwalk** | Analisis Firmware | Ekstraksi & inspeksi struktur image firmware mentah | [github.com/ReFirmLabs/binwalk](https://github.com/ReFirmLabs/binwalk) |
| **Open5GS** | Lab Core Network | Implementasi *open-source* 4G EPC & 5G Core (MME, HSS, AMF) — cocok untuk mempelajari alur *Attach* & cek IMEI/EIR secara lokal | [github.com/open5gs/open5gs](https://github.com/open5gs/open5gs) |
| **srsRAN Project** | Lab RAN 4G/5G | Implementasi *open-source* gNB/eNB berbasis SDR untuk riset protokol radio seluler | [github.com/srsran/srsRAN_Project](https://github.com/srsran/srsRAN_Project) |
| **Osmocom** | Riset Baseband | Ekosistem proyek *open-source* terbesar untuk riset protokol GSM/UMTS/LTE, SIM, dan *baseband* | [osmocom.org](https://osmocom.org/) |