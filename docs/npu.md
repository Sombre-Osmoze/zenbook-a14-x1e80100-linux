# NPU — Hexagon v73 (local LLM + embeddings) ⭐

The compute DSP (cDSP) runs **local LLM inference and embeddings** on the Hexagon
v73 NPU, at near-zero CPU cost. This is the deepest and most valuable find on
this laptop — it took the longest to unlock and everything here is reproducible.

## The one-line version

The cDSP firmware **hash-matches** `fastrpc_shell_unsigned_3` against its own
build before it starts any user process domain (PD). No public source ships the
matching shell, so FastRPC silently failed. The shell lives **only** inside the
ASUS Windows driver package. Extract it, add a Queue Monitor patch to FastRPC,
and the NPU runs.

## Results (verified on this machine)

| Benchmark | Value |
|---|---|
| `fastrpc_test -d 3 -U 1` | `Sum = 499500`, `Max = 999` ✅ |
| `llama-bench` qwen3-1.7b Q4_K | **pp512 1385 t/s, tg128 24.2 t/s** |
| `llama-embedding` Nomic-Embed-Text v1.5 | 768-dim vector on HTP0 ✅ |

## The full chain

```
llama.cpp (ggml-hexagon backend)          ← cross-built on x86
   └─ libcdsprpc.so (fastrpc v1.0.10 + Queue Monitor patch)
        └─ fastrpc.ko (in-tree)
             └─ cDSP (qccdsp8380.mbn, build c1-00046-HAMOA-1)
                  └─ fastrpc_shell_unsigned_3  ← hash-matched to firmware
                       └─ libggml-htp-v73.so   ← the DSP-side compute
```

## Step-by-step bring-up

### 1. Match the shell to the firmware (the root fix)

Your cDSP firmware build is `CDSP.HT.2.9.c1-00046-HAMOA-1` (check:
`strings /lib/firmware/.../qccdsp8380.mbn | grep QC_IMAGE_VERSION_STRING`).
`hexagon-dsp-binaries` ships `00069/00082/00094` — **all refused** with
`0x8000054f` (`AEE_EQURTBADASID`). The matching shell is in the ASUS Windows
driver package `asus-socpackage-48168.exe`.

```sh
# Download + extract the ASUS socpackage (7z-appended)
curl -o asus-socpackage-48168.exe "https://dlcdnets.asus.com/pub/ASUS/nb/Image/Driver/DriverPackage/48168/SOCPackage_forWebSite_Qualcomm_Z_V1.312.8100.0_48168.exe"
offset=$(grep -obUaP '7z\xBC\xAF\x27\x1C' asus-socpackage-48168.exe | head -1 | cut -d: -f1)
tail -c +$((offset+1)) asus-socpackage-48168.exe > pkg.7z && 7z x -oasus-48168 pkg.7z

# Install the 4 build-matched files
sudo mkdir -p /usr/share/qcom/x1e80100/ASUSTeK/zenbook-a14/dsp/cdsp
sudo cp asus-48168/QualcommBSP/qcnspmcdm_ext_cdsp8380/CDSP/{fastrpc_shell_unsigned_3,fastrpc_shell_3,libc++.so.1,libc++abi.so.1} \
        /usr/share/qcom/x1e80100/ASUSTeK/zenbook-a14/dsp/cdsp/

# Map the device-tree model -> that dir (libcdsprpc reads this)
sudo tee /usr/share/qcom/conf.d/hexagon-dsp-zenbook-a14.yaml >/dev/null <<'EOF'
machines:
  "ASUS Zenbook A14 (UX3407RA)":
    DSP_LIBRARY_PATH: x1e80100/ASUSTeK/zenbook-a14/dsp
    CDSP_ARCH: v73
EOF
```

### 2. Patch FastRPC for Queue Monitor (fastrpc#377)

This firmware is the **Windows-scheduler build**: its dspqueues drain only while
the host is inside the queue's monitor call. Upstream FastRPC never makes that
call, so every dspqueue client hangs. Rebuild FastRPC v1.0.10 with omarchy's two
patches (also saved in this repo under `patches/`):

```sh
git clone https://github.com/qualcomm/fastrpc && cd fastrpc
git checkout v1.0.10
# apply 0001-dspqueue-drive-Queue-Monitor-through-method-9.patch
# apply 0002-dspqueue-async-Queue-Monitor-pump-and-exit-cancel.patch
autoreconf -fi && ./configure --with-config-base-dir=/usr/share/qcom && make -j
sudo make install && sudo ldconfig
```

`DSPQUEUE_QUEUE_MONITOR=2` then actually drains dspqueues.

### 3. Cross-build llama.cpp hexagon (on an x86 host)

The Qualcomm toolchain image is **amd64-only** (contains the Hexagon SDK). Build
on any x86 box with Docker/podman, then scp the arm64 package back:

```sh
git clone https://github.com/armbrusl/x1e-npu
./x1e-npu/scripts/build-llamacpp-hexagon.sh ~/npu-build b11558
# → ~/npu-build/llama.cpp/pkg-linux/  (contains libggml-htp-v73.so)
tar czf npu-pkg.tar.gz -C ~/npu-build/llama.cpp pkg-linux
```

> **Rootless podman gotcha**: the script's `docker run -u $(id -u):$(id -g)`
> breaks under rootless podman (uid 1000 maps to a sub-uid). Use `-u 0:0`
> (in rootless podman, uid 0 → your host user).

### 4. Stage the DSP lib + run

```sh
# On the laptop
sudo cp pkg-linux/lib/libggml-htp-v73.so /usr/lib/dsp/cdsp/

export LD_LIBRARY_PATH=$PWD/pkg-linux/lib:/usr/local/lib
export ADSP_LIBRARY_PATH=/usr/lib/dsp/cdsp
export DSP_LIBRARY_PATH=/usr/lib/dsp/cdsp
export DSPQUEUE_QUEUE_MONITOR=2
export GGML_HEXAGON_DEVICES=HTP0

llama-bench -m qwen3-1.7b.gguf --device HTP0 -ngl 99 -t 2
llama-embedding -m nomic-embed-text-v1.5.Q8_0.gguf --device HTP0 -ngl 99 --pooling mean -f input.txt
```

## Dead ends (don't repeat)

- **QNN/DLC route** (`qnn-net-run` + precompiled `.dlc`): QNN's HTP backend
  defaults to **signed PD**, but QAIRT ships only **unsigned** skels → `-6 use
  testsig`. The `SIGNEDPD` switch is API-level, no CLI flag. Use llama.cpp
  hexagon instead (embeddings + LLM both work, plain GGUF, no DLC).
- **testsig / `ADSP_PROCESS_ATTRS=8`**: red herrings. The failure was a missing
  shell, not a signature. And `elfsigner.py -t <serial>` testsig is fuse-gated
  on retail silicon anyway.

## Positioning

The NPU is **memory-bound** at decode (~24 t/s at 1.7B — slower than CPU/GPU),
so it's the wrong tool for large-model generation. It's the **right** tool for:

- **Always-on, low-power inference** (~12 °C cooler than CPU, near-zero CPU load).
- **Embeddings** for codebase/memory indexing (→ pgvector).
- **Prompt processing** (1385 t/s prefill).

Generation of large models belongs on the (future) GPU workstation; the NPU is
the perception + memory-indexing layer. See the three-tier compute architecture
in the main README.

## Version notes

- Firmware: `c1-00046-HAMOA-1` (ASUS `socpackage-48168`).
- QAIRT 2.48 (public no-login download) — V73 skels staged to `/usr/lib/dsp/`.
- X1E80100 is **Hexagon v73**. (v79 = X2 Elite / glymur; v81 = X2 Elite Extreme.)
- The same playbook transfers to the **Zenbook A16 (X2 Elite, v81, 80 TOPS)** —
  just swap `libggml-htp-v81.so`.
