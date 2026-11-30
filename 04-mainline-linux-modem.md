# 04 — Linux Kernel Mainline & Stack Modem di HP Snapdragon

## Ringkasan

Stack modem mainline (postmarketOS / linux-msm), dari kernel sampai
userspace:

**Kernel — remoteproc:**
- `drivers/remoteproc/qcom_q6v5_mss.c` — driver Self-Authenticating
  Modem Subsystem: PIL, MBA, SCM ke QTEE. Ini yang me-load firmware
  modem dan menyerahkan autentikasi ke TrustZone.
- `drivers/remoteproc/qcom_q6v5_pas.c` — Peripheral Authentication
  Service untuk subsistem Qualcomm modern.
- Dokumentasi remoteproc — **koreksi:** URL di file asli
  (`driver-api/remoteproc.html`) 404; URL benar
  `https://docs.kernel.org/staging/remoteproc.html`

**Userspace — linux-msm:**
- `rmtfs` — daemon penyaji partisi EFS (`modemst1`, `modemst2`,
  `fsg`, `fsc`) ke DSP modem. Umumnya dijalankan `-r -P -s`.
- `pd-mapper` — pemetaan Protection Domain (modem, ADSP, CDSP).
- `tqftpserv` — server TFTP via QRTR untuk file MCFG modem.
- `qrtr` — layanan userspace Qualcomm IPC Router (AP ↔ Modem).
- `pil-squasher` — gabung `modem.mdt` + `modem.bXX` jadi `.mbn`.

**Userspace — telephony Linux:**
- **ModemManager** (`mmcli`) — daemon pengelola modem seluler,
  pembaca IMEI/SIM/data.
- **libqmi** (`qmicli`) — library + CLI untuk layanan QMI
  (DMS, NAS, WDS, UIM).

**postmarketOS:**
- `pmaports` — paket porting perangkat (firmware, `rmtfs`,
  issue tracker modem).
- Wiki Qualcomm mainlining + Modem — panduan mainlining SoC
  Snapdragon. (Keduanya timeout dari VM saat dicek 30 Nov 2026;
  cek ulang dari HP/PC.)

## Referensi

| Proyek / Sumber | Status 30 Nov 2026 | Tautan |
| :--- | :--- | :--- |
| Linux `qcom_q6v5_mss.c` | OK (200) | https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/drivers/remoteproc/qcom_q6v5_mss.c |
| Linux `qcom_q6v5_pas.c` | OK (200) | https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/drivers/remoteproc/qcom_q6v5_pas.c |
| Kernel Remoteproc Docs | 404 → pakai staging URL | https://docs.kernel.org/staging/remoteproc.html |
| `linux-msm/rmtfs` | OK (200) | https://github.com/linux-msm/rmtfs |
| `linux-msm/pd-mapper` | OK (200) | https://github.com/linux-msm/pd-mapper |
| `linux-msm/tqftpserv` | OK (200) | https://github.com/linux-msm/tqftpserv |
| `linux-msm/qrtr` | OK (200) | https://github.com/linux-msm/qrtr |
| `linux-msm/pil-squasher` | OK (200) | https://github.com/linux-msm/pil-squasher |
| ModemManager | TIMEOUT | https://gitlab.freedesktop.org/mobile-broadband/ModemManager |
| libqmi | TIMEOUT | https://gitlab.freedesktop.org/mobile-broadband/libqmi |
| postmarketOS `pmaports` | TIMEOUT | https://gitlab.postmarketos.org/postmarketOS/pmaports |
| Wiki Qualcomm mainlining | TIMEOUT | https://wiki.postmarketos.org/wiki/Qualcomm_mainlining |
| Wiki Modem | TIMEOUT | https://wiki.postmarketos.org/wiki/Modem |

## Relevansi ke BFR / ModemCaps

- Ini bagian paling operasional untuk BFR: `rmtfs` menjelaskan
  kenapa EFS disajikan sebagai layanan, bukan file biasa — dan
  kenapa BFR membaca EFS lewat Diag/QRTR, bukan dengan mount
  partisi mentah.
- `qcom_q6v5_mss.c` adalah referensi utama kalau suatu saat
  membandingkan perilaku modem Android vs mainline di perangkat
  yang sama (mis. Motorola Edge 70 Fusion).
- Terkait juga dengan goal SM8350 kernel CI: driver remoteproc
  yang sama dipakai di keluarga SM8350.
