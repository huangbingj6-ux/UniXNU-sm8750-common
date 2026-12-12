# UniXNU-sm8750-common (draft)

Shared SoC support for Qualcomm SM8750 (Snapdragon 8 Elite, Oryon), for UniXNU
arm64e bring-up.

Status: **DRAFT — not built, not booted.** Created 2026-12-12 as part of the
erhai (OnePlus Pad 2 Pro) arm64e / iPadOS 27 port.

## Layout
- `soc.toml` — SoC identity and component list (contains a placeholder revision)
- `configs/sm8750.config` — shared XNU config fragment
- `dts/sm8750.dtsi` — shared hardware description; MEASURED vs UPSTREAM values marked inline
- `patches/xnu-12377/` — XNU patches (adapted from sm8550, need review)
- `kits/Sm8750Platform/` — shared platform code (empty; to be filled from linux-sm8750 or sm8550 equivalents)

## Validation status
- PAC hardware on OPD2413 (SM8750): **verified Go** — FEAT_PAuth present,
  PACIA/AUTIA execute at EL0 without EL2 trap, pointer round-trip exact.
- SoC DTSI: **draft** — hardware addresses partially measured on device,
  GPU/SMMU/UFS-PHY values still need the pinned upstream DTSI.
- Build: not attempted.
- Boot: not attempted.

See AGENTS.md before making changes.
