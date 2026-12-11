# Snapintosh — Surface Pro 11 Port

![Snapintosh — macOS on Snapdragon; ASCII hands reaching toward a red chip](docs/assets/snapintosh-ascii-chip-red.png)

> **Upstream project:** This repository is a **Microsoft Surface Pro 11 (Snapdragon X Elite X1E80100)** port and fork of **[Snapintosh](https://github.com/Snapintosh/Snapintosh)** (originally created for the Snapdragon X2 Elite). All core EL2 monitor architecture, 16 KiB-to-4 KiB shadow MMU, SPTM/TXM mediation, `AdrenoX2` / `AdrenoMetal` / `air2ir3` graphics stack, and `q1n1` tooling come from **[Snapintosh](https://github.com/Snapintosh/Snapintosh)**.

Snapintosh boots stock Apple macOS 27 (build `26A428`, 12-core `T6041` / `mac16j`) on a **Microsoft Surface Pro 11** powered by the **Qualcomm Snapdragon X Elite (X1E80100 / Hamoa)**. It provides an EL2 monitor (hypervisor), native kext drivers, and host boot tooling that mediate Apple silicon platform contracts (SPTM, TXM, 16 KiB-to-4 KiB shadow page tables, AIC, ANS2 NVMe, and DART) for the stock macOS kernel.

Graphics run natively on the Surface Pro 11's **Adreno X1-85 (`gen70500` A7XX)** GPU through the Snapintosh driver stack:

- **AdrenoMetal.bundle** (`SnapMetal`): Metal userspace driver plug-in with A7XX command encoding.
- **AdrenoX2 + AdrenoDisplay** (`SnapAdreno`): IOGPU kernel extension and 120 Hz OLED display driver (`2880x1920`, IO-coherent, direct-source BGRA8888 scanout).
- **air2ir3**: AIR-to-Mesa `ir3` shader compiler.

There is no software, CPU, or paravirtual rendering path.

Surface Pro 11 peripherals are driven natively in macOS via dedicated kexts:

- **SnapSAMHID**: Surface Aggregator Module (SAM) GENI UART2 driver providing the Type Cover keyboard, battery (`IOPMPowerSource`), and a **native Apple Magic Trackpad 2 (`0x05AC:0x0265`) `IOHIDDevice`** that binds directly to stock macOS `AppleMultitouchTrackpadHIDEventDriver` + `AppleMultitouchDevice` (System Settings → Trackpad + 1–5 finger gestures).
- **SnapintoshQCC2072**: Native Qualcomm **WCN7850 Wi-Fi 7** driver.
- **SnapBTUART**: Qualcomm **WCN7850 Bluetooth 5.4** GENI UART14 `/dev/cu.BLTH` H4 driver for stock macOS `bluetoothd`.

Snapintosh boots together with the Surface Pro 11 fork of **[q1n1](https://github.com/sa3eedo12/q1n1/tree/sa3eedo12-sp11-boot)** (forked from **[Snapintosh/q1n1](https://github.com/Snapintosh/q1n1)**, itself based on Asahi Linux's `m1n1`), entered at EL2 via `slbounce` and driven over USB-C from a Mac host.

## Status (Surface Pro 11 — Verified Milestone: Boot 493)

This is experimental software targeting the **Surface Pro 11 (X1E80100)**.

| Area | State |
| --- | --- |
| macOS 27 Desktop | **VERIFIED.** Stock `26A428` (`mac16j` / `T6041`) boots across **12 physical Oryon v1 cores** and **26 GiB guest RAM** with 4K user pmaps (`--user-4k`), fine SPTM locks, and native PAC batching. |
| 120 Hz OLED + Metal A7XX | **VERIFIED.** Native `2880x1920` `ATNA30DW01-1` OLED runs at **120.00 Hz** (`CVDisplayLink` median `8.33 ms`) with hardware Metal on Adreno X1-85, `adreno_coherent=1` (`maintained=0 MiB`), direct-source BGRA8888 scanout (`~1.9–3.2 ms`/frame copy), and 100% 120 Hz relatch. |
| Thermals & CPU DVFS | **VERIFIED.** 3-cluster Qualcomm CPUCP SCMI DVFS (`0.81–3.44 GHz`, 0 refusals); sustained 20–30 min desktop sessions hold **54–61 °C** die temperature with EC fan policy untouched. |
| Storage (NVMe) | **VERIFIED.** Installed macOS 27 boots from and writes to the internal Samsung NVMe through a bounded, protected ANS2 GPT window. |
| Wi-Fi 7 (WCN7850) | **VERIFIED.** Native `SnapintoshQCC2072.kext` with full DHCP, HTTPS, and SSH stability across 25+ minute boots and clean PBL reset (`EE=0x0`) on exit. |
| Bluetooth 5.4 (WCN7850) | **VERIFIED.** Native `SnapBTUART.kext` (`/dev/cu.BLTH` @ 3.2 Mbaud) with atomic H4 RX framing and Broadcom VSC translation; stock `bluetoothd` stays permanently `State: On` (`0.0%` idle CPU) with live BLE and Classic discovery. |
| Type Cover Trackpad, Keyboard & Battery | **VERIFIED.** `SnapSAMHID.kext` drives keyboard, battery percentage/charging status, and a native Apple MT2 trackpad (`112.75x57.30 mm`, `2127x1081`) — **System Settings → Trackpad**, tap-to-click, 2-finger momentum scroll, pinch-to-zoom, and 3–4 finger gestures (`1,427/1,427` continuations matched, `0` dropped). |
| GPU Clocks (`--gpu-dvfs`) | **Static `687 MHz` (`--gpu-opp 4`) VERIFIED** with clean `PREPARE_SLUMBER` shutdown. Dynamic HFI scaling above `687 MHz` (`OPP 5–9`) is **EXPERIMENTAL** (tripped GMU `F2H_ERROR` -> `CM3_FAULT` after 18 votes on Boot 491; AOSS+GMU ACD support is next). |
| Not yet supported | Audio, cameras, sleep/wake, external displays, standalone (hostless) UEFI boot, and bare-metal 4K XNU. |

See [docs/STATUS.md](docs/STATUS.md) for detailed metrics and known issues, and [docs/SP11-HANDOFF.md](docs/SP11-HANDOFF.md) for the complete carry-over and launch guide.

## Required hardware

- A **Microsoft Surface Pro 11** with the **Qualcomm Snapdragon X Elite (X1E80100 / Hamoa)**, `ATNA30DW01-1` 120 Hz OLED panel, WCN7850 Wi-Fi/BT, and Surface Pro Type Cover.
- A **Mac host** running macOS 27, connected to the Surface Pro 11 over USB-C (`q1n1` EL2 proxy over USB-C).
- AC power or ≥50% battery is strongly recommended for any NVMe write or boot session.

## Architecture in brief

```mermaid
flowchart TD
    UEFI["Surface Pro 11 UEFI + slbounce (EL2)"] --> Q1N1
    Q1N1["q1n1 (sa3eedo12-sp11-boot): UEFI EL2 proxy<br/>USB-C link to Mac host"] --> MON
    MON["Snapintosh EL2 monitor (-DSNAP_PLATFORM_SP11=1)<br/>SPTM/TXM emulation, 16K-to-4K shadow MMU, fine locks,<br/>12-core T6041 SMP, CPUCP DVFS, ANS2 NVMe, Adreno X1-85 SMMU/ring"] --> XNU
    XNU["Stock macOS 27 mac16j kernel (EL1) + 4-bundle AuxKC<br/>(AdrenoX2, SnapSAMHID, SnapintoshQCC2072, SnapBTUART)"] --> USER
    USER["macOS 27 userspace<br/>WindowServer (120 Hz), bluetoothd, AppleMultitouchDevice,<br/>AdrenoMetal.bundle + air2ir3"]
    HOST["Mac host: tools/sp11-live-boot.py, sp11gpu.py"] -. USB-C .-> Q1N1
```

[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) explains the Snapintosh hypervisor layers in detail.

## Repository layout

| Path | Contents |
| --- | --- |
| `compat/` | Snapintosh EL2 monitor: SPTM/TXM mediation, fine locks, CPUCP/GPU DVFS, native PAC batching, interrupt/timer/device models, Adreno ring/SMMU mediation, NVMe ANS2 backend |
| `shadow/` | 16 KiB guest to 4 KiB hardware shadow page-table translator and memoization |
| `probes/` | Target monitor entry, 12-core `T6041` guest profile (`t6041_12c.py`), host image builder, and SP11 UEFI X1/X2 probe images (`probes/uefi/`) |
| `drivers/snap-sam-hid/` | Surface Pro 11 SAM UART2 driver: keyboard, battery, and native Apple MT2 trackpad (`sam-mt2.{h,c}`) |
| `drivers/snap-bt-uart/` | Surface Pro 11 WCN7850 Bluetooth 5.4 GENI UART14 `/dev/cu.BLTH` H4 driver (`bt-uart-ring.h`) |
| `drivers/snap-smc-empty/` | Minimal SMC stub kext + host tests |
| `drivers/snap-qcc2072/` | Submodule pointer to upstream [SnapQCC2072](https://github.com/Snapintosh/SnapQCC2072) (SP11 WCN7850 changes on local branch `sa3eedo12-sp11-wcn7850`) |
| `gpu/adreno-kext/` | Submodule pointers to upstream [SnapAdreno](https://github.com/Snapintosh/SnapAdreno) (`kext/`) and [SnapMetal](https://github.com/Snapintosh/SnapMetal) (`plugin/`) |
| `gpu/air2ir3/` | AIR-to-ir3 shader compiler (submodule [Snapintosh/air2ir3](https://github.com/Snapintosh/air2ir3)) |
| `tools/` | `sp11-live-boot.py`, `sp11_cpucp_preflight.py`, `sp11_bt_wcn7850.py`, `sp11-live-ssh-suite.py`, firmware/AuxKC builders, and ASan/UBSan host test suites |
| `docs/` | Surface Pro 11 carry-over guide ([SP11-HANDOFF.md](docs/SP11-HANDOFF.md)), architecture, bring-up studies, and status |

## Repositories & Upstream Attribution

This port builds directly on the **[Snapintosh](https://github.com/Snapintosh)** organization's repositories:

| Repository | Role |
| --- | --- |
| **[Snapintosh/Snapintosh](https://github.com/Snapintosh/Snapintosh)** | **Upstream Snapintosh project** (origin of the EL2 monitor, shadow MMU, SPTM/TXM, GPU architecture, and tools) |
| **[sa3eedo12/Snapintosh](https://github.com/sa3eedo12/Snapintosh)** | This repository — Surface Pro 11 (X1E80100) port |
| **[sa3eedo12/q1n1](https://github.com/sa3eedo12/q1n1/tree/sa3eedo12-sp11-boot)** | Surface Pro 11 `q1n1` EL2 proxy & `sp11gpu.py` (fork of **[Snapintosh/q1n1](https://github.com/Snapintosh/q1n1)**) |
| **[Snapintosh/SnapAdreno](https://github.com/Snapintosh/SnapAdreno)** | Upstream `AdrenoX2` + `AdrenoDisplay` kext |
| **[Snapintosh/SnapMetal](https://github.com/Snapintosh/SnapMetal)** | Upstream `AdrenoMetal.bundle` plug-in |
| **[Snapintosh/air2ir3](https://github.com/Snapintosh/air2ir3)** | Upstream AIR-to-ir3 shader compiler |
| **[Snapintosh/SnapQCC2072](https://github.com/Snapintosh/SnapQCC2072)** | Upstream Qualcomm Wi-Fi kext |

## Bring your own Apple & Qualcomm software

This repository ships **no Apple, Qualcomm, or Microsoft binaries, headers, or firmware**. Obtain them independently and place them under ignored local paths (`downloads/`, `build/`):

- **macOS 27 (`26A428`) restore image (IPSW)** (`j616cap` `kernelcache.release.mac16j` + `j700ap` boot set) and the **26A428 Kernel Debug Kit** at `/Library/Developer/KDKs/KDK_27.0_26A428.kdk`.
- **Adreno X1-85 firmware** (`gen70500_gmu.bin`, `gen70500_sqe.fw`) and **WCN7850 Wi-Fi / Bluetooth firmware** (`amss.bin`, `board-2.bin`, `hmtbtfw20.tlv`, `hmtnv20.bin`) from `linux-firmware` / Surface Pro 11 driver packages.
- **Reconstructed private Apple headers** (`*26A428.h`): rebuild locally from your own KDK and kernelcache following [AGENTS.md](AGENTS.md#recipe-a-header-for-a-private-apple-c-class-arm64e).

## Quick Start

1. Read [docs/BUILDING.md](docs/BUILDING.md) to prepare local inputs, build the kexts, and link the 4-bundle `mac16j` AuxKC (`AdrenoX2`, `SnapSAMHID`, `SnapintoshQCC2072`, `SnapBTUART`).
2. Read [docs/RUNNING.md](docs/RUNNING.md) and [docs/SP11-HANDOFF.md](docs/SP11-HANDOFF.md) for the cold-boot CPUCP preflight step, exact `tools/sp11-live-boot.py` launch command, and hardware safety rules.

## Warning

Snapintosh is an experimental EL2 hypervisor with full control of the machine:

- **It writes the internal NVMe SSD** (within a bounded GPT window). Back up everything and keep a Windows recovery image before testing.
- It programs clocks, voltages, GPU power domains, and memory-bandwidth votes directly. Keep thermal guards enabled, never submit a single `CP_MEMCPY > 1 MiB`, and keep static `--gpu-opp 4` (`687 MHz`) until dynamic GPU DVFS + ACD is qualified.

Use at your own risk.

## Legal & License

Snapintosh is an independent project and is not affiliated with, endorsed by, or sponsored by Apple, Qualcomm, Microsoft, ASUS, or Asahi Linux. Running macOS on non-Apple hardware may conflict with Apple's macOS software license agreement.

Project-owned code is MIT licensed (see [LICENSE](LICENSE)). Third-party components retain their original licenses; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and [LICENSES/](LICENSES/).

## Credits

Built directly on **[Snapintosh](https://github.com/Snapintosh/Snapintosh)** and the published work of:

- **Snapintosh** contributors (EL2 hypervisor, shadow MMU, SPTM/TXM mediation, `AdrenoX2`, `AdrenoMetal`, `air2ir3`, `q1n1`, `SnapQCC2072`).
- **Asahi Linux and m1n1**, **Mesa / freedreno**, **Linux `msm/drm` / `ath12k` / `btqca` / `surface_aggregator`**, **jprx (`qemu-sptm`, `darwin-vm`)**, **Apple Open Source (XNU)**, **slbounce** (Nikita Travkin), **linux-surface**, and **Acidanthera (`VoodooInput`)** / **VoodooI2C** protocol documentation.

## Documentation

| Read | For |
| --- | --- |
| [docs/SP11-HANDOFF.md](docs/SP11-HANDOFF.md) | Verified Boot 493 milestone, build/launch commands, safety invariants, and next engineering tracks |
| [docs/STATUS.md](docs/STATUS.md) | Detailed Surface Pro 11 hardware status, measured metrics, and known limitations |
| [docs/RUNNING.md](docs/RUNNING.md) | Launching and quiescing macOS 27 on Surface Pro 11 with `tools/sp11-live-boot.py` |
| [docs/BUILDING.md](docs/BUILDING.md) | Prerequisites, local Apple inputs, kext builds, and `mac16j` AuxKC linking |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Snapintosh EL2 hypervisor, shadow MMU, GPU, and driver architecture |
| [docs/SURFACE-PRO-11.md](docs/SURFACE-PRO-11.md) | Original SP11 port plan, gates, and hardware evidence log |
| [docs/SP11-UNIXNU-STUDY.md](docs/SP11-UNIXNU-STUDY.md) | Evaluation of bare-metal 4K XNU (`UniXNU` / Route B) vs. Snapintosh EL2 |
| [docs/SP11-120HZ-STUDY.md](docs/SP11-120HZ-STUDY.md) | Surface Pro 11 `ATNA30DW01-1` 120 Hz OLED timing & bring-up notes |
| [docs/SP11-GPU-BRINGUP-STAGES.md](docs/SP11-GPU-BRINGUP-STAGES.md) | Adreno X1-85 (`gen70500`) GMU/SMMU bring-up stages E1–E7 |
| [docs/SP11-INPUT-PLAN.md](docs/SP11-INPUT-PLAN.md) | Type Cover SAM UART2 protocol & HID bring-up |
| [docs/SP11-WIFI-STUDY.md](docs/SP11-WIFI-STUDY.md) | WCN7850 Wi-Fi 7 bring-up study |
| [docs/SP11-NVME-WINDOW.md](docs/SP11-NVME-WINDOW.md) | Bounded internal NVMe GPT window safety contract |
