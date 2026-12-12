# UniXNU-sm8750-common — Agent instructions

DRAFT SoC repository for Qualcomm SM8750 (Snapdragon 8 Elite / Oryon), created
as the first step of the erhai (OnePlus Pad 2 Pro OPD2413) arm64e / iPadOS 27
port. This repo is NOT validated by any build or boot. Treat every file as a
starting point, not as a reviewed source of truth.

## Read first
- UniXNU SoC guide: https://unixnu.com/zh/porting/soc-support
- UniXNU arm64e guide: https://unixnu.com/zh/porting/arm64e
- Reference implementation: https://github.com/UniXNU/UniXNU-sm8550-common

## What is measured vs draft
MEASURED on the actual OPD2413 unit (safe to keep):
- GICD 0x16000000+0x10000, GICR 0x16080000+0x200000, stride 0x40000
- UFS controller 0x1d84000
- timebase 19.2 MHz, DRAM base 0x80000000
- splash_region 0xFC800000+0x2B00000

CONFIRMED against pinned linux-sm8750 DTSI (commit e8702034..., 2026-12-12):
- GPU (Adreno 830, qcom,adreno-44050001): reg 0x3d00000+0x6d000, 0x3d9e000+0x2000; IRQ 300
- GMU 830.1: 0x3d6c000+0x32000; IRQ 304/305
- Adreno SMMU: 0x3da0000+0x40000
- UFS PHY: 0x1d80000+0x2000 (matches device measurement)
- soc.toml source_revision set to the real main commit

CONFIRMED: CPU compatible "qcom,oryon" matches the pinned linux-sm8750 DTSI.

STILL DRAFT / must be verified before promoting:
- MPIDR affinity layout vs the sm8550 SMP patch (assumed Affinity1 numbering)
- XNU patch applicability to xnu-12377 / arm64e
- CPU topology: 2 prime + 6 performance Oryon cores (matches OPD2413)

## Hard rules
1. Do not invent hardware addresses. If a value is unknown, mark it UPSTREAM
   and stop; fetch the pinned linux-sm8750 DTSI and read the real value.
2. Do not promote this repo to a device feed until a build resolves it and a
   device boot records the result in that device's porting notes.
3. Keep device-specific identifiers and proprietary firmware out of this SoC
   repo — they belong to the device repo and the user's local workspace.
4. Every patch copied from sm8550 must be reviewed for Oryon/xnu-12377 relevance.
