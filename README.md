# ASUS Zenbook A14 (UX3407RA) — Linux on Snapdragon X1E-80100

Bringing the **ASUS Zenbook A14** (Snapdragon X Elite / X1E80100) to a fully
usable state on **Void Linux + KDE Plasma 6 (Wayland)**, on a custom kernel —
with the **Hexagon NPU running local LLMs and embeddings**.

This repo documents everything we learned: what works, what's WIP, and the
exact fixes (kernel patches, firmware extraction, FastRPC shell-matching, NPU
bring-up). It is a **findings + how-to**, not a fork of the kernel or the
firmware. Sources and credits are linked throughout.

## The global situation

| Subsystem | Status | Detail |
|---|---|---|
| **Display / panel** | ✅ works | 2880×1800 eDP, 10bpc, 48–120 Hz |
| **Audio** | ✅ works | after two fixes (see [audio](docs/audio.md)) |
| **Camera** (OV02C10) | ✅ works | DT-only, CAMSS |
| **Iris video decode** | ⚠️ WIP | driver loads, decode fails (Radxa patches) |
| **NPU (Hexagon v73)** | ✅ **works** | LLM 1385 p/s + embeddings, see [npu](docs/npu.md) |
| **EC / fan control** | ✅ works | custom driver, see [ec](docs/ec.md) |
| **HDR** | ⚠️ WIP | black-screen on some paths, see [hdr](docs/hdr.md) |
| **Suspend/resume** | ⚠️ buggy | QMI/QRTR re-announce, see [suspend](docs/suspend-resume.md) |
| **KVM / microVM** | ❌ blocked | Gunyah owns EL2 (no KVM natively) |

## Hardware

- **Model**: ASUS Zenbook A14 `UX3407RA`
- **SoC**: Qualcomm Snapdragon X1E-80100 (12 Oryon cores, Adreno GPU, Hexagon v73 NPU)
- **Panel**: Samsung `ATNA40CU11-0` eDP — 2880×1800, 10 bpc, 48–120 Hz, HDR (616 nits PQ)
- **OS**: Void Linux (musl) + KDE Plasma 6.5.x on Wayland
- **Battery**: 70 Wh design (≈83 % capacity after 488 cycles)

## Kernel

- Base: `linux-next` `next-20261218` (7.4.0-rc7), branch `zenbook-a14-camera`.
- Dropped the Gerhold/Vesa remoteproc attach series (conflicted with upstream
  `early_boot`/`qcom_pas_attach`) — ADSP/CDSP boot via upstream `auto_boot`.
- Two Void packages: `linux-next` (7.4.0rc7_2, current) and
  `linux-linaro-arm64-laptops` (fix-sound 7.3.0_2, fallback).
- See [docs/kernel.md](docs/kernel.md) for the carried patches and branch map.

## Sections

- [Audio](docs/audio.md) — wsa884x PA-gain + remoteproc fix
- [Camera & Iris](docs/camera-iris.md) — OV02C10 + Iris codec WIP
- [NPU (Hexagon v73)](docs/npu.md) — **the full LLM/embeddings bring-up** ⭐
- [EC / fan](docs/ec.md) — fan control, hwmon driver, keyboard backlight
- [HDR](docs/hdr.md) — WIP, black-screen bisect
- [Suspend / resume](docs/suspend-resume.md) — QMI/QRTR re-announce bug
- [Power & battery](docs/power-battery.md) — tuning levers, PPD vs TLP
- [EL2 / KVM](docs/kvm.md) — why there's no KVM, and the Secure Launch path

## Credits

- **Alex Vinarskis** — [`linux-x1e80100-zenbook-a14`](https://github.com/alexVinarskis/linux-x1e80100-zenbook-a14) DT patches (OV02C10, audio, Iris).
- **icecream95** (Alyssa Rosenzweig) — `x1e-ec-tool` EC protocol + udev-hid-bpf.
- **serdeliuk** — upstream `asus-hamoa-ec` EC driver effort.
- **UnsignedChad** — [`t14s-x1e-npu`](https://github.com/UnsignedChad/t14s-x1e-npu) NPU/Genie reference.
- **armbrusl** — [`x1e-npu`](https://github.com/armbrusl/x1e-npu) llama.cpp hexagon build recipe.
- **omarchy** — fastrpc Queue Monitor patches + firmware shell-matching pattern.

## License

The documentation and findings in this repository are released into the
**public domain** (Unlicense). See [LICENSE](LICENSE) for the full text.

Credited third-party work, the FastRPC patches under `patches/`, and any
firmware/vendor binaries referenced are **not** covered by this dedication —
they remain under their own licenses (see the scope note in LICENSE).
