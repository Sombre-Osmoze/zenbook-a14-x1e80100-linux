# Kernel — branches, patches, build

## Base

`linux-next` `next-20261218` = **7.4.0-rc7**. Almost all carried patches were
upstream by then; only camera/Iris remained.

## Branches

| Branch | Base | State |
|---|---|---|
| `fix-sound` | next-20261021 | remoteproc dropped (superseded) |
| `zenbook-a14-clean` | next-20261218 | plain linux-next |
| `zenbook-a14-camera` | `zenbook-a14-clean` | + camera/Iris DT (**current**) |
| `zenbook-a14-hdr` | stable base | HDR commits (black-screen WIP) |

## Carried patches

- **OV02C10 camera** (Alex 0015) — NOT upstream, kept.
- **Audio over DP/HDMI** (Alex 0017, DP2 removed) — NOT upstream, kept.
- **Iris codec** (Alex 0018) — NOT upstream, kept.
- **HDMI port** (Alex 0016) — already upstream, dropped.
- **HDR** (4 custom DRM/MSM DP commits) — WIP, black-screen.

## Dropped

- **Gerhold/Vesa remoteproc attach series** — conflicted with upstream
  `early_boot` / `qcom_pas_attach`; ADSP/CDSP boot via `auto_boot`.

## Void packages

- `linux-next` = clean linux-next (7.4.0rc7_2 = camera branch), `_kernver`
  `7.4.0-rc7_2`.
- `linux-linaro-arm64-laptops` = fix-sound (7.3.0_2) — fallback.
- `linux` meta → `linux-linaro-arm64-laptops` (stable fallback).

## Known kernel-config gaps

- **`CONFIG_NF_TABLES`** not enabled — `nft` silently no-ops. Enable
  `NF_TABLES=m`, `NF_TABLES_INET=y`, `NFT_NAT/MASQ/REJECT/…=m` on the 7.x build,
  then point `iptables` symlinks at `xtables-nft-multi`.

## Key references

- Upstream late-attach: `16472c99f469`.
- Linaro CAMSS: `linaro-qcom-laptops/arm64-laptops-v7.3-rc1-camss-v13`.
- Iris firmware: `qcvss8380.mbn` via `alejandroqh/qcom-firmware-updater`.
- EL2/KVM: `ganyao114/xelite-el2-linux`, `slbounce`, `qebspil`.
