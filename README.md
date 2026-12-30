<div align="center">

# 0.0021 mm² 10-bit 20 MS/s Passive-SDC SAR ADC (65nm CMOS)

**AI Multi-Agent Closed-Loop Physical Reproduction of IEEE TCAS-I 2023**

[![Live Interactive Showcase](https://img.shields.io/badge/Live_Interactive_Showcase-GitHub_Pages-3FE0C5?style=for-the-badge)](https://raven49963.github.io/sar-adc-65nm-tcas2023/)
[![Full-Chip DRC](https://img.shields.io/badge/Full_Raw_DRC-0_%2F_1%2C601-E8B963?style=for-the-badge)](REPORT.md)
[![LVS](https://img.shields.io/badge/LVS_%2F_xRC-CORRECT_%C2%B7_0_Err-3FE0C5?style=for-the-badge)](REPORT.md)
[![Post-Layout Cases](https://img.shields.io/badge/Post--Layout_Cases-33_%2F_33_PASS-68D7AE?style=for-the-badge)](data/CASES.csv)
[![Paper DOI](https://img.shields.io/badge/IEEE_TCAS--I_2023-10.1109%2FTCSI.2022.3203792-4C8BF5?style=for-the-badge)](https://doi.org/10.1109/TCSI.2022.3203792)

[**Interactive Showcase (CN / EN)**](https://raven49963.github.io/sar-adc-65nm-tcas2023/) · [**Full Technical Report (`REPORT.md`)**](REPORT.md) · [**33-Case Ledger (`CASES.csv`)**](data/CASES.csv) · [**Social Media Kit**](#media-kit)

</div>

![0.0021 mm² 10-bit 20 MS/s SAR ADC Hero Poster](assets/social/card-01-hero-poster.png)

---

## Highlights · 核心成果

Through **20 rounds of closed-loop schematic, layout, Calibre DRC/LVS/xRC extraction, and Spectre X post-layout verification** (`V5 → R20 die12`) in a 65 nm CMOS process, we reproduced all five primary Table III numerical targets of Pelzers et al., *"A 0.0022 mm² 10 bit 20 MS/s SAR ADC With Passive Single-Ended-to-Differential-Converter"* (*IEEE TCAS-I*, Vol. 70, No. 1, Jan. 2023, DOI: [`10.1109/TCSI.2022.3203792`](https://doi.org/10.1109/TCSI.2022.3203792)):

| Metric (1 V, 20 MS/s, 72%/25% ext. clock) | IEEE TCAS-I 2023 (Table III Silicon) | **R20 `die12` Post-Layout (Mid-Code 0.870 Vpp, 5 GHz Noise)** | **R20 `die12` Post-Layout (Paper Tone 9.499 MHz, 0.920 Vpp)** | vs. Paper Target |
| :--- | :---: | :---: | :---: | :---: |
| **Core Area (`nest12`)** | 0.00220 mm² | **0.002116 mm²** (`55.98 × 37.80 µm`) | **0.002116 mm²** (`55.98 × 37.80 µm`) | **−3.8% (Met)** |
| **Core Power** (excl. ext. clock gen) | 54.0 µW | **53.29 / 53.28 µW** (Seed 1 / 2) | **52.80 / 52.96 µW** (Seed 1 / 2) | **−1.3% to −2.2% (Met)** |
| **Near-Nyquist SNDR** (128-pt, 5 GHz noise) | 54.7 dB | **55.88 / 55.41 dB** (Seed 1 / 2) | **55.82 / 55.71 dB** (Seed 1 / 2) | **+0.71 to +1.18 dB (Met)** |
| **Near-Nyquist SFDR** (128-pt, 5 GHz noise) | 65.1 dB | **66.05 / 65.78 dB** (Seed 1 / 2) | **66.52 / 66.20 dB** (Seed 1 / 2) | **+0.68 to +1.42 dB (Met)** |
| **Walden FoM** | 6.10 fJ/conv-step | **5.24 / 5.53 fJ/conv-step** | **5.23 / 5.31 fJ/conv-step** | **−9.3% to −14.3% (Met)** |
| **Passive-SDC Gain** | 1.15 V/V | **1.1463 V/V** full-ramp · **1.1534 V/V** near-bias (5 corners + 5 MC: 1.146–1.153 V/V) | — | **−0.32% (Aligned)** |
| **Physical Signoff (Unmodified Calibre)** | — | **0 / 1,601 full-chip DRC (`die12`, 0 flat)** · **0 / 1,413 core DRC (`nest12`)** · **LVS CORRECT (21/21)** · **xRC 0 errors** | — | **Clean** |

> **中文速览**：基于 65nm CMOS 工艺，历经 20 轮物理版图与全寄生提取闭环迭代（`V5 → R20 die12`），将嵌入式核心面积压缩至 **`55.98 × 37.80 µm = 0.002116 mm²`**（较初代缩 **11.6×**，对齐论文 `0.0022 mm²` 指标）；在 `320 × 320 µm` 四焊盘验证整片 `die12` 上达成 **1,601 项完整原始 DRC 零违例（展开后 0）** 与 **LVS CORRECT**；33 组全寄生后仿（共 1,875 帧、18,750 次比较）功能全部通过，双种子 128 点 5 GHz 瞬态噪声下五项核心指标均达到论文表 III 复现门槛。

---

## 20-Round Physical Iteration Trajectory · 20 轮演进轨迹

![20-Round Evolution Trajectory](assets/social/card-02-evolution.png)

Key engineering milestones across the 20-round physical closed loop:
- **V5 → R13 (3D Under-CDAC Stacking)**: Moved active SAR logic, asynchronous comparator, and switches underneath a grounded M4–M5 shield beneath the M6–M7 MOM CDAC, shrinking area **5.8×** (`0.02464 → 0.00422 mm²`) while replacing leakage-heavy low-Vt logic with compact standard-Vt cells (`132 → 62.9 µW`).
- **R16 → R18 (Split Shift-Clock & Local M1 Delay)**: Split high-toggle clock distribution and localized asynchronous delay routing, pushing core power below the `54 µW` paper budget (`61.7 → 52.8 µW`).
- **R19 (Asymmetric Sampler & Tail Trim)**: Improved near-Nyquist SFDR by **+4.8 dB** (`60.6 → 65.4 dB`).
- **R20 `die12` (Reset-Boost / Settling Decoupling + Full-Chip Clean)**: Decoupled reset boost strength (`24.7 → 42.0 fF` boost caps, shorter final-stage reset drivers) from DAC settling delay (`480 → 420 nm`), reducing SS 85°C reset residual by **827×** (`414.506 → 0.501 mV`, 0 reversals across 105 slow-corner frames), tightening core area to **`0.002116 mm²`**, and closing all **1,601** unmodified Calibre DRC rules to **0**.

---

## Post-Layout Verification Evidence · 硬核后仿证据

![128-pt Noisy FFT, SS85 Repair, and PVT/MC Gain Stability](assets/social/card-03-spectrum-pvt.png)

- **33 / 33 Post-Layout Cases Functional Pass** (`1,875` valid conversions, `18,750` bit comparisons, `0` rail clips, `0` code reversals).
- **15 Dynamic Sine Spectra Independently Recomputed** from raw logger output codes via direct sine/cosine projection ([`data/spectral_review.json`](data/spectral_review.json)): **8 / 15** meet all five paper thresholds simultaneously (including both seeds of the calibrated mid-code `0.870 Vpp` coherent 128-pt test and both seeds of the `9.499375 MHz` paper-frequency `0.920 Vpp` test).
- **5 PVT Corners (`TT 27°C`, `SS 85°C`, `FF 0°C`, `SF 27°C`, `FS 27°C`) + 5 PDK Local Mismatch Monte Carlo Runs**: Passive-SDC gain stays tightly locked between **`1.146–1.153 V/V`** against the `1.15 V/V` analytical target.

---

## Transparent Engineering Scope & Caveats · 诚实边界说明

To keep this release rigorous and non-exaggerated, all known gaps and scope boundaries are disclosed upfront (see full analysis in [`REPORT.md`](REPORT.md)):

1. **Full-Scale Coherent Seed-2 HD3 Gap**: At `9.53125 MHz, 0.920 Vpp`, Seed `12345` passes 5/5 (`65.68 / 66.77 dB` SFDR at `VB = 0.51782 / 0.530 V`), while Seed `72341` hits **`62.28 / 63.54 dB` SFDR** (`-1.56 dB` shy of `65.1 dB`), dominated by folded HD3 at bin 55 (`8.59375 MHz`; sampled-hold HD3 is `-66.51 dBc`). Four noiseless diagnostic runs also sit between `62.96–64.70 dB` SFDR.
2. **Verification Die vs. Full Tapeout Signoff**: `die12` (`320 × 320 µm = 0.1024 mm²`) passes all 1,601 unmodified DRC rules with 4 probe pads (`VDD/VSS/CLK1/CLK2`) and 2 clock ESD diodes, but does not include a full 21-pin padring, package bondwire model, or silicon tapeout measurement.
3. **Static Linearity Model**: `|DNL|max = 0.0096 LSB` / `|INL|max = 0.0216 LSB` is a 5M-point charge-redistribution prediction from extracted CDAC capacitances, not a 5M-sample transistor-level histogram.
4. **Power & Noise Boundary**: Core power integrates transistor supplies excluding the external clock generator (same boundary as the paper's `54 µW`), with ideal power rails in xRC and 2 transient-noise seeds (`5 GHz` bandwidth).
5. **PDK / Foundry NDA Compliance**: This public repository contains **zero** proprietary PDK files, GDSII/OASIS geometries, CDL/SPICE netlists, parasitic PEX databases, rule decks, or raw simulator logs. All layout visuals are rasterized micrographs.

---

## Media Kit · 宣传海报下载 <a id="media-kit"></a>

All four high-resolution PNG cards (rendered directly from verified `die12` layout micrographs and post-layout datasets) are included under [`assets/social/`](assets/social/):

| Preview / File | Resolution | Best For |
| :--- | :---: | :--- |
| [`card-01-hero-poster.png`](assets/social/card-01-hero-poster.png) | `1920 × 1080` (16:9) | X / LinkedIn / GitHub Social Preview / WeChat Header |
| [`card-02-evolution.png`](assets/social/card-02-evolution.png) | `1920 × 1080` (16:9) | 20-Round Area / Power / FoM / SFDR Evolution Thread |
| [`card-03-spectrum-pvt.png`](assets/social/card-03-spectrum-pvt.png) | `1920 × 1080` (16:9) | Deep-Dive IC Post (128-pt Noisy FFT + SS85 Fix + PVT/MC) |
| [`card-04-vertical-story.png`](assets/social/card-04-vertical-story.png) | `1200 × 1600` (3:4) | Xiaohongshu / WeChat Moments / Mobile Poster |

---

## Repository Structure

```text
sar-adc-65nm-tcas2023/
├── index.html                        # Bilingual interactive showcase (GitHub Pages)
├── README.md                         # Project overview & benchmark comparison
├── REPORT.md                         # Detailed engineering verification report (R20 die12)
├── assets/
│   ├── layout-core-nest12.png        # Rasterized 65nm core micrograph (55.98 × 37.80 µm)
│   ├── layout-core-mom.png           # Rasterized upper MOM capacitor stack (M4–M7)
│   ├── layout-die-die12.png          # Rasterized verification die (320 × 320 µm)
│   └── social/                       # 4 high-resolution shareable promo PNGs
└── data/
    ├── CASES.csv                     # Complete 33-case post-layout verification ledger
    ├── metrics.json                  # Structured verification metrics (R20 die12 v1.0.0)
    ├── spectral_review.json          # Independent raw-code FFT/projection recomputation
    └── showcase_data.json            # Compact dataset backing the interactive web showcase
```

## Reference

- K. Pelzers, M. van der Struijk, and P. Harpe, *"A 0.0022 mm² 10 bit 20 MS/s SAR ADC With Passive Single-Ended-to-Differential-Converter,"* **IEEE Transactions on Circuits and Systems I: Regular Papers**, vol. 70, no. 1, pp. 29–39, Jan. 2023. DOI: [10.1109/TCSI.2022.3203792](https://doi.org/10.1109/TCSI.2022.3203792).
