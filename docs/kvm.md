# EL2 / KVM — why there's no KVM

## The block

`/dev/kvm` never appears. `CONFIG_KVM=y` is built in, yet
`/proc/misc` has no `kvm` entry. **Cause is not config**:

- **Gunyah owns EL2** on X1E80100 (`gunyah_hyp_mem@80000000` in `hamoa.dtsi`).
- Linux boots at **EL1** (`__boot_cpu_mode = BOOT_CPU_MODE_EL1`).
- `is_hyp_mode_available()` is false → KVM init returns `-ENODEV`.

No config symbol fixes this (`CONFIG_KVM_ARM_HOST` is 32-bit ARM only).
pKVM is not an escape hatch either (`do_pkvm_init` needs EL2 too).

## The Secure Launch path (proven on X1E80100)

KVM **at EL2 works** on X1E80100 via Secure Launch:

```
shim → qebspil (pre-boots ADSP/CDSP in UEFI)
     → slbounce (Secure Launch via MS-signed tcblaunch.exe; drops Gunyah → EL2)
     → GRUB → EL2 Linux  (KVM + VHE work)
```

References: `ganyao114/xelite-el2-linux` (Yoga Slim 7x), `slbounce`, `qebspil`.

## Cost of EL2 (host-wide)

- **Iris video decode + Venus encode disabled** (video-fw iommus missing in EL2 DT).
- **Adreno GPU + CDSP NPU survive**.
- No EFI runtime vars, no `/dev/rtc`, Secure Boot off.

## Decision

**Deferred** until the base kernel is stable + BIOS updated. For now, microVMs
run on QEMU TCG (emulated). The heavy VM / SEV-SNP work belongs on the future
Threadripper PRO workstation (see the three-tier architecture).
