# Power & battery

## Battery health

- Design **70.01 Wh**, full **58.11 Wh** = **83 % capacity** (17 % degraded),
  **488 cycles**.
- Battery life currently ~4 h light use (high baseline draw; fan + CPU boost
  behavior). Planned optimizations (below) target ~7 h.

## Tuning levers (impact order)

1. **cpufreq / CPPC** — EAS + energy model
2. **cpuidle** — deep states
3. **devfreq** — Adreno + NoC/ICC interconnect
4. **remoteproc autosuspend** — power off ADSP/CDSP when idle
5. **display** — PSR, 60 Hz, backlight
6. **PM QoS / CPU-boost**
7. **memory self-refresh**
8. **thermal** — EC fan (done)

## Decisions

- **TLP vs PPD**: use **power-profiles-daemon (PPD)**. TLP was uninstalled
  (conflicts with PPD). PPD's `platform_profile` is the native KDE hook.
- **Docker → podman**: rootless podman for local dev (no root daemon, lower
  idle overhead). Docker kept only until every image is migrated.
- **KDE idle refresh**: drop to 60/30 Hz on idle (Plasma feature) — TBD.

## Filesystem / I/O

Planned SSD migration with sector alignment + power tuning:

```
# /etc/modprobe.d/nvme.conf
options nvme_core default_ps_max_latency_us=0
```

Mount options: `noatime,nodiratime,compress=zstd,discard=async` (btrfs).
zram swap with zstd.

## WireGuard / NATS / PostgreSQL (distributed AI)

The laptop is a **leaf node** of a larger cluster (JetStream for some subjects).
Target: mostly-idle with demanding spikes.

- **WireGuard**: built as module (`CONFIG_WIREGUARD=m`), `modprobe wireguard`.
- **NATS**: leaf node, JetStream for selected subjects.
- **PostgreSQL + AGE + pgvector**: native (not Docker); serves the distributed
  AI memory layer. `ips` (intrusion prevention) moves to on-demand.

## KVM note

`/dev/kvm` does **not** exist — see [docs/kvm.md](kvm.md). MicroVMs on this
laptop run on **QEMU TCG** (emulated), ~3–5× slower, boot 60–120 s. The heavy
VM/SEV-SNP work belongs on the (future) Threadripper workstation.
