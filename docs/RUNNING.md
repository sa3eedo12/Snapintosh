# Running on Surface Pro 11

> This repository is the **Surface Pro 11** port of **[Snapintosh](https://github.com/Snapintosh/Snapintosh)**. For upstream Snapintosh's `tools/cycle.py` workflow, see **[Snapintosh/Snapintosh](https://github.com/Snapintosh/Snapintosh/blob/main/docs/RUNNING.md)**.

This document walks through booting stock macOS 27 (`26A428`) on a **Microsoft Surface Pro 11 (X1E80100)** from a Mac host over USB-C using `tools/sp11-live-boot.py` and the SP11 `q1n1` proxy.

> Read the warning in [README.md](../README.md) first. A run drives real clocks, GPU power domains, and a writable internal NVMe partition window.

## Prerequisites

1. **Surface Pro 11 booted into `q1n1` at EL2** (via `slbounce` -> `q1n1` from [sa3eedo12/q1n1](https://github.com/sa3eedo12/q1n1/tree/sa3eedo12-sp11-boot)) and connected to the Mac host over USB-C.
2. **`Q1N1_SP11_TREE`** set to your local checkout of `sa3eedo12/q1n1` on branch `sa3eedo12-sp11-boot`.
3. **macOS 27 (`26A428`) installed** into the bounded SP11 NVMe GPT window (`build/sp11-nvme/window-installed.json`; see [SP11-NVME-WINDOW.md](SP11-NVME-WINDOW.md) and [FULL-INSTALL.md](FULL-INSTALL.md)).
4. **Local inputs & build artifacts ready** ([BUILDING.md](BUILDING.md) and [SP11-HANDOFF.md](SP11-HANDOFF.md)):
   - EL2 monitor (`build/sp11-installed-mon-dvfs7-fine-all/xnuboot.bin`)
   - 4-bundle `mac16j` autoload AuxKC (`AdrenoX2`, `SnapSAMHID`, `SnapintoshQCC2072`, `SnapBTUART`)
   - Trust cache additions for `AdrenoMetal.bundle`
   - Adreno X1-85 (`gen70500`) and WCN7850 Wi-Fi/BT firmware in `downloads/firmware/`
5. AC power or ≥50% battery, and **only one hardware client running at a time**.

## Step 1: Cold-boot CPUCP Cluster Wake (Fresh Power-On Only)

Immediately after a fresh cold power-on into `q1n1`, Oryon CPU Clusters 1 and 2 have not yet been woken, so Qualcomm CPUCP `LEVEL_GET` reads `[1, 0, 0]`. Wake cores `0x10000` (slot 4) and `0x20000` (slot 8) via `PSCI_CPU_ON (0xC4000003)` into `sp11-live-boot.py`'s WFE park stub (`0x5041524B31535031` at `0xfd0000400 + slot * 64`). Once woken, CPUCP publishes `[1, 1, 1]` and remains awake across subsequent warm boots back to `q1n1`.

## Step 2: Launch macOS 27 Desktop (Verified Boot 493 Configuration)

```sh
SNAP_TXM_ASPACE_WIDE=1 \
Q1N1_SP11_TREE="$Q1N1_SP11_TREE" \
python3 -u tools/sp11-live-boot.py \
  --monitor build/sp11-installed-mon-dvfs7-fine-all/xnuboot.bin \
  --auxkc build/auxkc-adreno-sam-wifi-bt-sp11-mac16j-mt2/aux-adreno-sam-wifi-bt-autoload.kc \
  --trust-additions build/arm64e-compiler/lenient-a7xx-bgra-pipe-icons-nocopy/trust-additions.json \
  --nvme-window build/sp11-nvme/window-installed.json --nvme-installed --nvme-writable \
  --txm-native-image build/sp11-installed-mon/txm-native-sp11.bin --txm-reduced-security \
  --wdt-no-pmu --hide-amx --t6041-12c --smp-cores 12 --guest-ram-gb 26 \
  --user-4k --sysreg-zero --refmod-skip --dt-syscfg-empty \
  --cpu-dvfs-preflight --gpu-opp 4 --gpu-va-wide --present-beam --refresh 120 \
  --sam-input --wifi-wcn7850 --bt-wcn7850 \
  --extra-boot-args "adreno_coherent=1" \
  --report-out build/sp11-report.bin \
  --watchdog 1800
```

Useful optional flags:
- `--extra-boot-args "adreno_coherent=1 sam_legacy_mouse=1"` — fall back from native Apple MT2 trackpad to the legacy `SnapSAMPointer` relative mouse mode.
- `--early-stop-delay SECONDS --capture-panel PATH.png` — stop after the first `AdrenoDisplay` present + delay and capture the panel framebuffer before cleanup.
- `python3 tools/dvfs_report.py build/sp11-report.bin` — decode CPU/GPU DVFS and thermal counters after a run exits.

## Step 3: Clean Return to `q1n1`

Inside macOS, click **Apple menu → Restart** (or let `--watchdog` expire). APFS flushes cleanly, the EL2 monitor traps `EV_DEVICE_RESET`, and `sp11-live-boot.py` automatically:

1. Restores WCN7850 BT UART14 clocks/GPIOs,
2. Reverts the OLED panel to 60 Hz,
3. Resets WCN7850 Wi-Fi cleanly back to PBL (`EE=0x0`), and
4. Halts SQE, sends HFI `PREPARE_SLUMBER`, disables GPU SMMU context banks, restores clocks, and collapses CX GDSC (`cx_collapsed`).

## Optional Guest SSH Diagnostics

Once macOS desktop and Remote Login are up, `tools/sp11-live-ssh-suite.py` runs bounded userspace diagnostics (app launch timings, VM/CPU sampling, JIT and HTTPS verification, crash/log collection) and saves results under `build/sp11-ssh-suites/`:

```sh
python3 tools/sp11-live-ssh-suite.py \
  --host <guest-ip> --user <guest-user> --key <path-to-private-key>
```

> **Guest SSH tips:** Use `/usr/bin/log` (not bare `log`), and avoid running `/usr/bin/python3` on the guest (it triggers the Xcode Command Line Tools install dialog).

## Hardware Safety Rules

- Never submit a single `CP_MEMCPY` larger than 1 MiB.
- Never read reserved/write-only `IPCC` offsets (`0x00408000 + 0x04 / +0x0C`).
- Keep static `--gpu-opp 4` (`687 MHz`) for daily use. Dynamic `--gpu-dvfs` above OPP 4 can trip a GMU `CM3_FAULT` that latches `GX_GDSCR` on until a full hardware power-off cycle (hold Power until completely off, then boot back into `q1n1`).
- Never modify tracked sources between preparation/qualification and boot.
