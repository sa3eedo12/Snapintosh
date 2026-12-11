# Status — Surface Pro 11 (Snapdragon X Elite X1E80100)

> This repository is the **Surface Pro 11** port of **[Snapintosh](https://github.com/Snapintosh/Snapintosh)**. For the upstream Snapdragon X2 Elite status and roadmap, see **[Snapintosh/Snapintosh](https://github.com/Snapintosh/Snapintosh/blob/main/docs/STATUS.md)**.

Verified hardware status on a **Microsoft Surface Pro 11** (Snapdragon X1E80100 Hamoa, Adreno X1-85, `2880x1920` `ATNA30DW01-1` 120 Hz OLED, Samsung NVMe, WCN7850 Wi-Fi 7 / BT 5.4, Surface Type Cover) running stock **macOS 27 build `26A428`** (`mac16j` / 12-core `T6041`) through **Boot 493**.

## What Works (VERIFIED on Hardware)

| Subsystem | Evidence & Verified Metrics |
| --- | --- |
| **Boot & SMP** | Stock `mac16j` (`26A428`) boots reliably to macOS 27 desktop on **12 physical Oryon v1 cores** (`--t6041-12c --smp-cores 12 --guest-ram-gb 26`) with `--user-4k` (4K user pmaps), fine-grained SPTM locks, and native PAC batching. Full 30-minute runs finish cleanly with zero panics or WindowServer crashes. |
| **120 Hz OLED Display** | `AdrenoDisplay` (`ADRENO_DISPLAY_REFRESH_OPTIN=1`, `--refresh 120 --present-beam`) drives the `2880x1920` panel at **120.00 Hz** (`CVDisplayLink` median `8.33 ms`). Direct-source BGRA8888 scanout + `adreno_coherent=1` (`maintained=0 MiB`, skipping >2 TB of redundant CPU flushes per session) reduces frame copy time to **`1.9–3.2 ms`** and lowers WindowServer RT kernel CPU by ~10x. |
| **Adreno X1-85 Metal GPU** | Hardware Metal rendering via `AdrenoX2` + `AdrenoMetal.bundle` (A7XX encoding) + `air2ir3`, wide VA (`--gpu-va-wide`), asynchronous IB execution, and zero software fallback. Static `--gpu-opp 4` (`687 MHz`) runs 30-minute sessions with `RBBM_INT=0x0`, `CP_HWF=0x0`, and clean `PREPARE_SLUMBER` + `cx_collapsed` shutdown. |
| **Thermals & CPU DVFS** | Dynamic 3-cluster Qualcomm CPUCP SCMI DVFS (`0.81–3.44 GHz`, `0` refusals, `0` thermal clamps) keeps die temperature at **54–61 °C** across 20–30 minute desktop sessions. Surface EC chassis/fan control remains unmodified. |
| **Internal NVMe Storage** | Writable ANS2 virtual controller backed by a bounded, protected GPT partition window on the internal Samsung NVMe (`--nvme-installed --nvme-writable`). Clean Apple menu -> Restart flushes APFS and returns cleanly to `q1n1`. |
| **Wi-Fi 7 (WCN7850)** | Native `SnapintoshQCC2072.kext` (`wcn7850-rocksolid`) connects via macOS Wi-Fi with full DHCP, HTTPS, and SSH throughput across 25+ minute sessions and cleanly resets back to PBL (`EE=0x0`) on exit. |
| **Bluetooth 5.4 (WCN7850)** | Native `SnapBTUART.kext` (GENI UART14 `/dev/cu.BLTH` @ 3.2 Mbaud) with complete-packet atomic H4 RX buffering, `0xFE37/0xFE29` -> `0x2041/0x2042` scan rewrite, and `0xFE3B` stats emulation. Stock `bluetoothd` stays permanently `State: On` / `Discoverable: On` at `0.0%` idle CPU (`0` restarts/drops), streaming live BLE advertising reports (`46+` events) and Classic inquiry results to System Settings → Bluetooth. |
| **Type Cover Trackpad, Keyboard & Battery** | `SnapSAMHID.kext` (GENI UART2 @ 4 Mbaud) provides keyboard, battery/AC status (`IOPMPowerSource`), and **`SnapSAMTrackpadDevice`** (`IOHIDDevice`, `0x05AC:0x0265`) binding natively to stock macOS **`AppleMultitouchTrackpadHIDEventDriver`** + **`AppleMultitouchDevice`** (`Critical Errors = 0`, `ResetCount = 0`, exact `112.75x57.30 mm` / `2127x1081` SP11 sensor). **System Settings → Trackpad** appears with full gesture controls; verified `1,427/1,427` 3–4 finger hybrid continuation packets matched (`0` dropped, `MaxMt2Fingers = 4`). Runtime fallback via `sam_legacy_mouse=1`. |

## Experimental / In Progress

| Area | Current State & Remaining Work |
| --- | --- |
| **Dynamic GPU DVFS (`--gpu-dvfs`) & ACD** | **EXPERIMENTAL.** Up to `OPP 6` (`800 MHz`), 18/18 HFI votes succeeded in `0.063 ms` mean, but vote #19 (`OPP 5/6` transition, Boot 491 @ 41.4 s) hit GMU `F2H_ERROR` -> `CM3_FAULT`, latching `GX_GDSCR` on until a cold hardware power cycle. Above `800 MHz` (`OPP 9`, `1,100 MHz`, Boot 490) also requires AOSS+GMU ACD. Keep static `--gpu-opp 4` (`687 MHz`) for daily boots until fixed. |
| **Zero-CPU-copy scanout** | **PLANNED.** Eliminating the remaining ~1.9–3.2 ms/frame CPU dirty-row copy in `AdrenoDisplay` (via GPU blit or direct scanout target) is the other main Q1N1 animation optimization left. |

## Known Limitations & Not Supported

- **Remaining animation drops:** Heavy WindowServer blur/minimize/Spotlight animations still show occasional frame drops at static `687 MHz` GPU + 16 KiB-to-4 KiB EL2 shadow MMU overhead.
- **Not supported:** Audio, cameras, sleep/wake, external displays, and standalone (hostless) UEFI booting (a Mac host over USB-C + `q1n1` is still required).
- **Bare-metal 4K XNU (`UniXNU` / Route B):** Evaluated in [SP11-UNIXNU-STUDY.md](SP11-UNIXNU-STUDY.md) — UNIMPLEMENTED. Would remove shadow MMU / NV2 overhead and the host tether, but requires building XNU from source plus native EL1 Hamoa drivers (NVMe/SMMUv3, DPU, GENI, Adreno GMU/SMMU, Wi-Fi/BT).

## Carry-Over & Next Steps

See [SP11-HANDOFF.md](SP11-HANDOFF.md) for the exact build recipes, cold-boot CPUCP prerequisite, verified Boot 493 launch command, hardware safety rules, and recommended next tracks.
