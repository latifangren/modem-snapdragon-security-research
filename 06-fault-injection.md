# 06 — Serangan Fisik Hardware (Fault Injection: VFI / EMFI)

## Ringkasan

Ketika software sudah tertutup (BootROM tidak bisa dibaca, signature
tidak bisa dipalsu), serangan pindah ke fisik: ganggu tegangan atau
medan elektromagnetik tepat di saat pengecekan signature berjalan,
sehingga pengecekan itu gagal / terlewat.

- **VFI (Voltage Fault Injection)** — turunkan/naikkan VCC sesaat.
- **EMFI (Electromagnetic Fault Injection)** — pulsa elektromagnetik
  ke chip, tanpa kontak listrik langsung.

## Referensi

### ChipWhisperer (newaetech)

Toolchain hardware + software open-source standar untuk VFI dan
side-channel analysis.

- https://github.com/newaetech/chipwhisperer (OK 200)

### Vlind Glitch — Black Hat Europe 2022

**"Vlind Glitch: A Blind VCC Glitching Technique to Bypass the
Secure Boot of the Qualcomm MSM8916 Mobile SoC"** — Vicente Arnau
& Hector Marco.

Intinya: teknik *blind* — tidak butuh source atau binary BootROM.
Glitch VCC di momen yang tepat membypass secure boot BootROM
MSM8916/APQ8016, didemokan di development phone board. "Blind"
di sini penting: biasanya glitch butuh tahu kode yang di-glitch;
Vlind tidak.

- Sitasi + abstrak: https://citation.thinkst.com/talk/83579
- Halaman sitasi tersimpan lokal:
  `papers/Vlind-Glitch-BH-EU-2022-citation-page.html`
- Jadwal BH EU-22: https://www.blackhat.com/eu-22/briefings/schedule/
  (403 bot-wall)
- **Slide PDF publik belum ketemu** (30 Nov 2026). Pola URL
  `i.blackhat.com/eu-22/...` yang ditebak mengembalikan XML error,
  bukan PDF. Jangan klaim punya slide-nya sebelum ketemu sumber
  yang benar.

### Keyless Entry — eMMC RPMB dengan EMFI (WiSec 2024)

**"Keyless Entry: Breaking and Entering eMMC RPMB with EMFI"** —
Aya Fukami & Richard Buurke (University of Amsterdam / Netherlands
Forensic Institute).

RPMB (Replay Protected Memory Block) di eMMC/UFS/NVMe menyimpan
data yang integritasnya dijamin autentikasi HMAC dengan pre-shared
key. Paper ini membuktikan autentikasi RPMB bisa di-glitch dengan
pulsa elektromagnetik: data di RPMB dua eMMC target berhasil
ditulis ulang dengan data sembarang **tanpa tahu key**, tanpa
merusak data lain. Target: tiga eMMC dari satu produsen besar.

- arXiv:2511.22340 — https://arxiv.org/abs/2511.22340
- PDF (diunduh, 12 halaman, 5,9 MB):
  `papers/Keyless-Entry-RPMB-EMFI-arXiv-2511.22340.pdf`
- DOI: 10.1145/3643833.3656114 (WiSec 2024, hlm. 145–155)
- **Koreksi tahun:** ini paper WiSec 2024. Tanggal 27 Nov 2025
  adalah upload ke arXiv, bukan tanggal paper.
- Portal arXiv cs.CR: https://arxiv.org/list/cs.CR/recent (OK 200)

## Kenapa ini masuk koleksi modem

- RPMB adalah tempat devinfo / lock state bootloader disimpan di
  banyak perangkat Qualcomm (lihat juga GBL exploit di bawah).
  Kalau autentikasi RPMB bisa di-glitch, asumsi "lock state tidak
  bisa diubah tanpa key" runtuh — setidaknya di level fisik.
- Vlind Glitch adalah jawaban atas pertanyaan "kenapa BootROM
  yang tidak bisa dibaca tetap bisa dibypass".
- Keduanya menjelaskan kenapa vendor menambahkan mitigasi fisik
  (Knox Vault, bus anti-replay — Bagian 02), bukan cuma mitigasi
  software.

## Catatan tambahan (temuan saat pembangunan koleksi, 30 Nov 2026)

- **Kaspersky ICS CERT — Black Hat Asia 2026 (21–24 Apr 2026):**
  pengumuman soal kerentanan BootROM Snapdragon (MSM/MDM) lewat
  EDL, akses fisik → kontrol penuh modul modem. Masih pengumuman,
  bukan advisory lengkap. Masuk watchlist di `README.md`.
- Repo `hicode002/qualcomm_gbl_exploit_poc` (muncul di pencarian):
  PoC GBL unsigned di partisi `efisp` yang menulis ulang devinfo
  RPMB via `QCOM_VERIFIEDBOOT_PROTOCOL`. Belum dimasukkan sebagai
  referensi resmi koleksi — perlu verifikasi repo + sumber primer
  dulu sebelum didaftarkan.
