# Camera & Iris video codec

## Camera (OV02C10) — ✅ working

DT-only port on branch `zenbook-a14-camera` (off `zenbook-a14-clean` =
`next-20261218`), 5 cherry-picks with **zero conflicts**:

- CCI + CAMSS block (Linaro)
- OV02C10 sensor + csiphy0-2 (Alex Vinarskis patch 0015)
- Iris enablement

Result: CAMSS + 16 video nodes; the OV02C10 front camera works.

**Quirk**: Google Meet camera toggle on/off breaks streaming (CAMSS re-init) —
non-blocking.

## Iris video codec — ⚠️ WIP (decode fails)

Driver + firmware load (`/dev/video1` decoder, `/dev/video2` encoder) but decode
fails with `capture: driver decode error` (1 frame).

**Missing**: the Radxa Iris patches — decode-order output, larger CAPTURE pools,
error timestamps, NOSHOW recycling — from `radxa-pkg/qcom-va-driver`.

### Firmware extraction (the `qcvss8380.mbn` dangling symlink)

Linux-firmware ships `qcvss8380.mbn` `.zst`-compressed, and the ASUS-specific
blob is a dangling symlink. Extracted the real ASUS-native blob from Qualcomm's
Oct 2026 Windows driver via `alejandroqh/qcom-firmware-updater` (no Windows
needed), sha256 `7db5c12e…`, installed at `qcom/x1e80100/ASUSTeK/zenbook-a14/`.

## Video encode (Venus/VIDC)

H264 encode works (FFmpeg). Separate from Iris.
