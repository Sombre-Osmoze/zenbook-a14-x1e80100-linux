# HDR — WIP (black-screen on some paths)

The panel is HDR-capable (Samsung `ATNA40CU11-0`, 10 bpc, PQ EOTF, 616 nits).
Getting KDE to drive it in HDR has been a running fight.

## What works

HDR content (YouTube in the Helium browser) displays with the HDR badge. The
DRM connector properties are exposed, KDE recognizes HDR, and the framebuffer
runs ARGB2101010 (10 bpc).

## What's WIP — the black screen

Two separate black-screen problems, two different causes:

### 1. `edrPolicy: "always"` → black screen

Setting `edrPolicy` to `"always"` in `~/.config/kwinoutputconfig.json` black-
screens: the compositor outputs PQ values the eDP panel can't handle without
proper backlight integration.

**Workaround**: delete `~/.config/kwinoutputconfig.json` to reset; keep
`edrPolicy: "never"`. SDR-in-HDR tone mapping (KDE 6.5.5 `sdrGamutWideness`) is
the software fallback.

### 2. The kernel HDR patch set → black screen at commit 1

Four custom DRM/MSM DP commits (expose `hdr_output_metadata` / `max_bpc` /
`Colorspace`, program HDR infoframe SDP via GENERIC1, send VSC SDP with
colorimetry) were adapted against the dp refactor. `msm.ko` compiles clean, but
the **black screen persists** — it's not the stale struct fields.

**Prime suspect**: the `flush_commit` hook (per-commit SDP update from
`msm_atomic_commit_tail`) — it fires every commit and touches DP SDP registers
mid-commit.

**Next step**: bisect the 4 HDR commits one at a time (boot-test each) to
isolate which one black-screens.

### 3. Historical: `max_bpc` NULL state crash

`drm_connector_attach_max_bpc_property()` dereferences `connector->state`, which
is NULL at init for bridge connectors (`drm_bridge_connector_init()` uses
`drmm_connector_init()`, which skips `.reset()`). **Fix**: call
`connector->funcs->reset(connector)` first. (Already fixed; recorded for
posterity.)

## Working KDE HDR config

`~/.config/kwinoutputconfig.json` (Plasma 6.5.5), for `eDP-1`:

```json
{
  "highDynamicRange": true,
  "wideColorGamut": true,
  "sdrGamutWideness": 1,
  "colorProfileSource": "EDID",
  "edrPolicy": "never",
  "maxBitsPerColor": 10
}
```

## Known remaining gap

Colors slightly desaturated vs iPhone 16 Pro — a KDE compositor tone-mapping
issue, not a driver bug.

## Deferred

- External-screen recheck of the HDR patch set.
- Upstreaming the (working subset of) HDR patches to MSM DP maintainers.
