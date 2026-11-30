# 07 — Referensi Tambahan: Source Code Qualcomm, Reverse Engineering & Lab Jaringan Seluler

## Ringkasan

Peralatan untuk mendalami tiga hal: membaca source resmi Qualcomm,
membedah binary firmware, dan membangun lab jaringan seluler sendiri
(untuk menguji alur Attach / EIR / IMSI secara lokal, tanpa operator).

## Source resmi Qualcomm

| Proyek | Status 30 Nov 2026 | Tautan |
| :--- | :--- | :--- |
| CodeLinaro (CLO) — penerus CodeAurora/CAF: kernel, ABL, QMI, subsistem Android | TIMEOUT | https://git.codelinaro.org/clo/la |
| quic — repo open-source resmi Qualcomm (toolchain, Linux, Hexagon) | OK (200) | https://github.com/quic |

## Reverse engineering

| Tool | Kegunaan | Status | Tautan |
| :--- | :--- | :--- | :--- |
| Ghidra | Disassembler + decompiler NSA; ARM64, ELF, bootloader | OK (200) | https://github.com/NationalSecurityAgency/ghidra |
| Rizin | Framework RE ringan, CLI | OK (200) | https://github.com/rizinorg/rizin |
| QEMU (Hexagon target) | Emulasi Qualcomm Hexagon DSP — CPU modem MPSS | OK (200) | https://github.com/qemu/qemu |
| Binwalk | Ekstraksi + inspeksi struktur image firmware mentah | OK (200) | https://github.com/ReFirmLabs/binwalk |

Catatan: QEMU Hexagon adalah tool yang sama dengan yang dipakai
Check Point untuk fuzzing handler QMI di CVE-2020-11292
(Bagian 05) — fuzzing handler modem tanpa perangkat fisik.

## Lab jaringan seluler

| Platform | Kegunaan | Status | Tautan |
| :--- | :--- | :--- | :--- |
| Open5GS | 4G EPC + 5G Core open-source (MME, HSS, AMF) — pelajari alur Attach & cek IMEI/EIR secara lokal | OK (200) | https://github.com/open5gs/open5gs |
| srsRAN Project | gNB/eNB 4G/5G berbasis SDR — riset protokol radio | OK (200) | https://github.com/srsran/srsRAN_Project |
| Osmocom | Ekosistem open-source terbesar untuk GSM/UMTS/LTE, SIM, baseband | TIMEOUT | https://osmocom.org/ |

## Alur lab yang disarankan

1. **Open5GS saja dulu** — jalankan core network lokal, amati
   alur Attach dan di mana EIR dicek (atau tidak dicek —
   bandingkan dengan TS 23.401 §5.3.2.1 di Bagian 01).
2. **srsRAN + SDR** — kalau mau sampai layer radio; butuh
   hardware SDR, jangan dibeli dulu sebelum Open5GS jalan.
3. **Ghidra + QEMU Hexagon** — untuk yang mau membedah firmware
   modem; mulai dari `modem.mdt`/`.mbn` yang sudah dipahami
   strukturnya lewat `pil-squasher` (Bagian 04).

## Relevansi ke BFR / ModemCaps

- Ghidra/Rizin adalah tool yang dipakai di teardown ModemCaps
  (`docs/modemcaps/` di BFR-WEBUI-GO) — koleksi ini melengkapi
  dokumentasi itu dengan konteks lab + source resmi.
- Open5GS adalah cara paling aman untuk menguji perilaku
  EIR/IMEI: lokal, terkontrol, tanpa menyentuh jaringan operator.
