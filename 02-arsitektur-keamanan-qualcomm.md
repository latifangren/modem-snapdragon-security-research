# 02 — Arsitektur Keamanan Qualcomm, Secure Boot, TEE & Attestation

## Ringkasan

Rantai kepercayaan Qualcomm, dari silicon sampai aplikasi:

- **PBL (Primary Bootloader, BootROM)** — root of trust di ROM,
  memverifikasi SBL/XBL.
- **QFPROM eFuse** — sekali tulis: `OEM_PK_HASH`, anti-rollback,
  debug policy. Kunci QTI vs kunci OEM dipisah (dual-signing);
  repo `qualcomm/security-profiles` mendokumentasikan model ini.
- **TME / TrustZone (QTEE)** — Trusted Execution Environment;
  MBA (Modem Boot Authenticator) dan PAS (Peripheral Authentication
  Service) memverifikasi firmware modem sebelum jalan (lihat Bagian 04).
- **SPU / Knox Vault (Samsung)** — co-processor keamanan terisolasi,
  bus I2C anti-replay, proteksi tampering fisik. Relevan karena
  BFR juga punya jalur Samsung/Shannon.
- **AOSP Key & ID Attestation** — hardware-backed attestation di
  TEE/StrongBox, termasuk `Tag::ATTESTATION_ID_IMEI` (Tag 714).
  IMEI yang di-attest berasal dari hardware, bukan dari string
  yang bisa diedit di userspace.
- **AOSP Verified Boot (AVB)** — chain of trust + rollback index.
- **Qualcomm Security Bulletins** — buletin bulanan resmi; daftar CVE
  modem MPSS, QTEE, ABL, WLAN, kernel. Ini sumber pertama kalau ada
  CVE baru (mis. CVE-2025-27062 / CVE-2025-47383 di Bagian 05).

## Referensi

| Referensi | Status 30 Nov 2026 | Tautan |
| :--- | :--- | :--- |
| Qualcomm Documentation Portal (80-80022-11, 80-70020-11, 80-70018-11) | OK (200) | https://docs.qualcomm.com/ |
| qualcomm/security-profiles | OK (200) | https://github.com/qualcomm/security-profiles |
| Qualcomm Security Bulletins | OK (200) | https://www.qualcomm.com/company/product-security/bulletins |
| AOSP Key & ID Attestation | OK (200) | https://source.android.com/docs/security/features/keystore/attestation |
| AOSP Verified Boot (AVB) | OK (200) | https://source.android.com/docs/security/features/verifiedboot |
| Samsung Knox Documentation | OK (200) | https://docs.samsungknox.com/ |

## Relevansi ke BFR / ModemCaps

- Alasan Phase 0 BFR read-only ada di sini: EFS/modemst dilindungi
  rantai PBL → QFPROM → MBA/PAS. Write sembarangan bukan cuma
  berisiko brick, tapi bisa menabrak signature yang tidak bisa
  diperbaiki dari userspace.
- `OEM_PK_HASH` menjelaskan kenapa Firehose loader harus cocok
  dengan OEM (lihat Bagian 03, VIP di `bkerler/edl` Issue #439).
- Attestation Tag 714 menjelaskan kenapa "IMEI di build.prop"
  tidak sama dengan IMEI yang dilihat sistem.

## Yang perlu dibaca dulu

1. Qualcomm Security Bulletins — biasakan cek bulanan.
2. `qualcomm/security-profiles` — model dual-signing, singkat.
3. AOSP Verified Boot — rollback index, penting untuk kasus
   downgrade di Bagian 05 (Xperia).
