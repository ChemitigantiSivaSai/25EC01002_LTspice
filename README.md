# LTspice Exercise – EC2L104 Introduction to EDA Tools

**Name:** Chemitiganti Siva Sai  **Roll No:** 25EC01002
**Course:** EC2L104 – Introduction to EDA Tools (Dr. Akshay K), IIT Bhubaneswar

SPICE (BSIM4, LEVEL 54) simulation of the PTM 65 nm n-MOSFET in LTspice, with
all post-processing and plotting done in Python. The folders follow the
question numbers (S1–S7) of the *LTspice Exercise* handout.

## Folder map

| Folder | Question | What is inside |
|---|---|---|
| `Report/` | – | Final report PDF |
| `S1_Read_the_Card/` | S1 – Read the card | Original PTM 65 nm model card (`.op` results for L = 65n / 70n are in the report) |
| `S2_Transfer_Characteristic/` | S2 – ID–VG at VDS = 50 mV and 1.1 V | LTspice schematic, model card, exported data, `S2.py`, plots, extracted VTH / ION / IOFF table |
| `S3_Output_Characteristic/` | S3 – ID–VD family, gds and ro | Model card, exported data (VGS = 0.3 / 0.6 / 0.9 / 1.5 V), `S3.py`, plots |
| `S4_Physics_Check/` | S4 – UA = UB = 0 and VSAT × 100 | Schematic, two modified model cards, data, TCAD CSVs, comparison scripts, plots |
| `S5_Parametric_Variation/` | S5 – 14 parameter sweeps | Schematic, 14 model cards, `data/`, `scripts/`, `python_plots/`, `ltspice_screenshots/` |
| `S6_Approximate_Match/` | S6 – Fit to TCAD (`nfit`) | Schematics, fitted model card, SPICE and TCAD data, `S6_Approximate_Match.py`, overlay and difference plots |
| `S7_CMOS_Inverter/` | S7 – CMOS inverter VTC | Schematic, model card, data, `S7_CMOS_Inverter.py`, plots |

## S5 numbering (same as the exercise table)

01 VTH0 · 02 TOXE · 03 L · 04 XL · 05 LINT · 06 W · 07 WINT · 08 NDEP ·
09 NSD · 10 XJ · 11 NGATE · 12 U0 · 13 VSAT · 14 RDSW
Files are named `S5_<nn>_<PARAM>_...` in every sub-folder.

## How to run

```bash
pip install -r requirements.txt
python S2_Transfer_Characteristic/S2.py
python S5_Parametric_Variation/scripts/S5_01_VTH0.py
```

Every script changes into its own folder first, so it can be launched from
anywhere. LTspice schematics (`.asc`) load their model card (`.pm`) from the
same folder; open the `.asc` file in LTspice and press Run.

## Notes

* Currents are for W = 1 µm, so values read directly as A/µm.
* `S5_Parametric_Variation.asc` currently points to the U0 card
  (`S5_12_U0_model_card.pm`). To run another sweep, change the `.inc` line,
  the model name and the `.step param` line to that parameter.
* S4 needs the two modified cards: `S4_no_UA_UB_model_card.pm` and
  `S4_100xVSAT_model_card.pm` (the schematic currently uses the VSAT one).
