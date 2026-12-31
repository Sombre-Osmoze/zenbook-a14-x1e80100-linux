# Audio — two fixes for working speakers

## 1. Remoteproc attach series (the hang + no-sound)

Rebasing onto `linux-next` `next-20261021` pulled upstream late-attach
(`16472c99f469`, `early_boot` + `qcom_pas_attach`), which collided with the
carried Gerhold/Vesa remoteproc attach series. Result: ADSP bring-up broke —
no sound + intermittent hang.

**Fix**: drop the attach series (14 files reset to `linux-next/master`), restore
upstream `auto_boot`. ADSP/CDSP then boot cleanly.

## 2. wsa884x PA gain regression (speakers silent)

After the remoteproc fix, the audio stack came up with **no dmesg errors**, but
speakers were silent — "devices show, no real audio." Root cause is a **PA gain
value-scale mismatch**:

- Driver `wsa884x.c` exposes `SpkrLeft/Right PA` with range **0–6**
  (`SOC_SINGLE_RANGE_TLV("PA Volume", …, 0x0, 0x1f, …)` in source, but the
  running control reports 0–6).
- UCM `codecs/wsa884x/two-speakers/SpeakerSeq.conf` issues
  `cset "SpkrLeft PA Volume" 12` — **out of range**, so WirePlumber's cset
  silently fails and PA stays at its default (−7.5 dB).

**Workaround** (immediate):

```sh
amixer -c 0 sset "SpkrLeft PA" 6
amixer -c 0 sset "SpkrRight PA" 6
```

**Proper fixes**:

- **A (persistent, userspace)**: `sed 's/PA Volume'"'"' 12/PA Volume'"'"' 6/'` in
  `SpeakerSeq.conf`.
- **B (kernel)**: reconcile the wsa884x PA range (0–6 vs UCM's 0–31) in the
  carried kernel.

## Alex's audio patch (0017) — DP2 removal

Alex Vinarskis' audio-over-DP patch added a `displayport-2-dai-link` referencing
`&mdss_dp2`, but the Zenbook A14 only has **2 USB-C DP ports** (DP0 + DP1) —
`mdss_dp2` is disabled and never probes. Its HDMI codec DAI never registers, so
the sound card gets stuck in deferred probe: `DisplayPort2 Playback: codec dai
not found`, breaking all audio.

**Fix**: remove the `displayport-2-dai-link` block (keep DP0 + DP1 only).
