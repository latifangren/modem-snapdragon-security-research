# 05 — Riset Eksploitasi N-Day / 0-Day (MPSS, QTEE, ABL, Kernel) & Kasus Xperia

## A. Eksploitasi Modem (MPSS) & TrustZone (QTEE)

### CVE-2020-11292 — Check Point Research (2021)

Heap overflow di handler QMI voice `qmi_voicei_srvcc_call_config_req`
(service `voice`, handler 0x64). Handler mengalokasikan 0x5B90 byte
di heap modem, lalu menyalin konteks panggilan (0x160 byte per
panggilan) tanpa memeriksa jumlah maksimum — nilai 0xFF di field
jumlah panggilan menimpa heap sampai ~0x10322 byte. Ditemukan dengan
fuzzing AFL + QEMU (Hexagon) terhadap handler QuRT, di SM8150 /
Pixel 4. Dilaporkan ke Qualcomm 8 Okt 2020, patch tersedia Des 2020,
publikasi 6 Mei 2021. Dampak: patching RAM modem MPSS langsung dari
Android — baca SMS, histori panggilan, dengar percakapan.

- Writeup: https://research.checkpoint.com/2021/security-probe-of-qualcomm-msm/ (OK 200)
- NVD: https://nvd.nist.gov/vuln/detail/CVE-2020-11292 (OK 200)

### CVE-2025-27062 & CVE-2025-47383

- CVE-2025-27062 — memory corruption / eskalasi lokal pada penanganan
  exception IPC/modem Qualcomm.
  NVD: https://nvd.nist.gov/vuln/detail/CVE-2025-27062 (OK 200)
- CVE-2025-47383 — kerentanan pada komponen Data Modem Qualcomm.
  NVD: https://nvd.nist.gov/vuln/detail/CVE-2025-47383 (OK 200)
- Catatan: kedua NVD hidup, tapi detail teknis publiknya masih minim
  di file asli. Perlu writeup lanjutan kalau sudah ada.

### Black Hat USA 2019 — Gong & Pi (Tencent Blade Team)

**"Exploiting Qualcomm WLAN and Modem Over-The-Air"** — QualPwn.
CVE-2019-10540: overflow di firmware WLAN (pre-auth 802.11, buffer
global 10 item diisi 11 item) → eksekusi kode di WLAN → jebol
isolasi WLAN–modem → kontrol modem. CVE-2019-10538: dari WLAN ke
kernel Linux. Juga dibahas: PIL, MBA, `pil_reclaim_mem`, dan celah
TOCTOU di modem, plus teknik bypass Secure Boot modem untuk memasang
live debugger baseband. Slide PDF sudah diunduh (62 halaman):

- `papers/BH-USA-2019-Gong-Pi-Exploiting-Qualcomm-WLAN-and-Modem-Over-The-Air.pdf`
- InfoconDB: https://InfoconDB.org/con/black-hat/black-hat-usa-2019/exploiting-qualcomm-wlan-and-modem-over-the-air
- Jadwal BH US-19: https://www.blackhat.com/us-19/briefings/schedule/ (403 bot-wall)

### Bacaan latar TrustZone / baseband

- **Bits, Please! (Gal Beniamini)** — seri mendalam QSEE/QTEE dan
  Trusted Applications. https://bits-please.blogspot.com/ (OK 200)
- **Google Project Zero** — riset baseband, modem, hardware isolation.
  https://googleprojectzero.blogspot.com/ (OK 200)

## B. Studi Kasus Sony Xperia XZ2 / XZ3 (SDM845 — Varian Jepang)

Rantai yang dipakai untuk mengubah `Bootloader unlock allowed: No`
menjadi `Yes`:

1. **Downgrade firmware** ke security patch lama yang masih rentan —
   pakai **`munjeni/newflasher`** (OK 200,
   https://github.com/munjeni/newflasher).
2. **Temp root** dengan `tama-mroot` (j4nn), memanfaatkan
   **CVE-2020-0041** (Android Binder, kernel Linux) — untuk backup
   partisi TA (Trim Area) sebelum unlock.
   NVD: https://nvd.nist.gov/vuln/detail/CVE-2020-0041 (OK 200)
3. **Ubah flag unlock** dengan `xperable`, memanfaatkan
   **CVE-2021-1931** — memory corruption di `LinuxLoader` UEFI ABL.
   NVD: https://nvd.nist.gov/vuln/detail/CVE-2021-1931 (OK 200)
4. **Referensi source ABL:** Qualcomm `LinuxLoader` (UEFI EDK2),
   CodeLinaro — https://git.codelinaro.org/clo/la/abl/tianocore/edk2
   (TIMEOUT dari VM; cek ulang dari HP/PC.)

## Pelajaran untuk kerjaanmu

- Pola "downgrade → temp root → ubah flag" adalah pola yang sama
  dengan yang harus diwaspadai di AVB rollback index (Bagian 02):
  rollback protection ada justru untuk memutus rantai ini.
- CVE-2020-11292 relevan langsung dengan BFR: QMI adalah jalur
  yang sama dengan yang dipakai BFR untuk membaca modem — bedanya
  BFR memakai pesan QMI/Diag yang valid, bukan payload fuzzing.
- Jangan pernah menjalankan PoC exploit ini ke HP harian.
  Koleksi ini untuk memahami arsitektur + batas, bukan untuk
  menjalankan exploit.
