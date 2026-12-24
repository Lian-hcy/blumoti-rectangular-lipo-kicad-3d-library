# Blumoti Rectangular Pouch LiPo 3D STEP & KiCad Footprint Library (61 Standard LP / ICP / BMP Models)

Open-source mechanical CAD envelopes (**ISO-10303-21 AP214 solid `.STEP`**) and **KiCad v7/v8 PCB courtyard footprints (`.kicad_mod`)** for **61 standard rectangular lithium polymer (LiPo) pouch cell sizes** cross-referenced against **3,231 zero-tooling-fee production dies** manufactured by **Shenzhen Blumoti Energy Co., Ltd.** ([https://www.blumoti-sz.com](https://www.blumoti-sz.com)).

## Engineering DFM Clearance Rules Built Into This Library

1. **Mainstream Automated Flat-Winding + Custom High-Density Z-Stacking**: Over 90% of mainstream `300 mAh - 10,000 mAh+` commercial handheld, scanner, POS, and external medical battery packs run on high-yield automated flat-winding lines, complemented by custom Z-stacking for locked-cavity upgrades and `12 Ah - 80 Ah` (`418.8 Wh/kg`) semi-solid UAV cells.
   - Online 3,231-Die Cavity Sizer & Instant Free `.STEP` Generator (Zero Email Gate): **[https://www.blumoti-sz.com/battery-size-finder/](https://www.blumoti-sz.com/battery-size-finder/)**
2. **Z-Axis Cyclic Swelling Allowance (`+8%`)**: Every `.kicad_mod` courtyard reserves `+8%` thickness clearance (`T_bay >= 1.08 x T_bare`) to absorb 500-cycle electrode expansion without stressing display glass or enclosures.
3. **Seiko / TI PCM + Harness Fold Allowance (`+2.8 mm`) & Pin-1 Polarity**: Reserves `+2.8 mm` (+`0.5 mm` assembly margin) along the tab-exit axis for ABLIC (Seiko) / TI protection ICs, `10k NTC` thermistors, and JST / Molex harnesses.
   - JST (`SH 1.0 / GH 1.25 / ZH 1.5 / PH 2.0 / XH 2.5`) & Molex (`PicoBlade 1.25`) Pin-1 Polarity Reference: **[https://www.blumoti-sz.com/battery-connectors-pinout-chart/](https://www.blumoti-sz.com/battery-connectors-pinout-chart/)**
4. **Small Prototype Samples Welcome (`1-20 pcs`) -> Custom Tooling -> Mass Production**:
   - **Stage 1 (Bench & EVT Samples)**: `1-20 pcs` paid custom-wired prototype samples welcome (`~15-day` turnaround with PCM, `10k NTC` & signed Pin-1 connector; [Request 24h DFM Review & Sample Quote](https://www.blumoti-sz.com/contact-quote/)).
   - **Stage 2 (Custom Tooling & Pilot Runs)**: Zero bare-cell die NRE across 3,231 ready dies (or custom tooling after sample sign-off), `500-1,000 pcs` Rolling-Stock Pack Lots on active evergreen cells (`LP103450 / LP803450 / LP603450 / LP503040 / LP502030 / LP503035`), and `3,000-10,000 pcs` fresh slurry coating.

## Complete 61-Model LP / ICP / BMP Rectangular Pouch LiPo Index

| LP / Blumoti Die | IEC 61960 Code | Bare Cell (T x W x L) | Safe Housing Bay | Nominal Rating | Solid 3D STEP |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [`LP013050` / `BMP013050`](https://www.blumoti-sz.com/pouch-cells/lp013050-013050/) | `ICP1/30/50` | `1 x 30 x 50 mm` | `>=1.24 x 30.5 x 53.3 mm` | `3.7V` (100 mAh) | [`BMP013050.step`](3d_step_models/BMP013050.step) |
| [`LP153040` / `BMP153040`](https://www.blumoti-sz.com/battery-size-finder/?q=153040) | `ICP2/30/40` | `1.5 x 30 x 40 mm` | `>=1.78 x 30.5 x 43.3 mm` | `3.7V` (110 mAh) | [`BMP153040.step`](3d_step_models/BMP153040.step) |
| [`LP302025` / `BMP302025`](https://www.blumoti-sz.com/battery-size-finder/?q=302025) | `ICP3/20/25` | `3 x 20 x 25 mm` | `>=3.4 x 20.5 x 28.3 mm` | `3.7V` (120 mAh) | [`BMP302025.step`](3d_step_models/BMP302025.step) |
| [`LP302030` / `BMP302030`](https://www.blumoti-sz.com/pouch-cells/lp302030-302030/) | `ICP3/20/30` | `3 x 20 x 30 mm` | `>=3.4 x 20.5 x 33.3 mm` | `3.7V` (170 mAh) | [`BMP302030.step`](3d_step_models/BMP302030.step) |
| [`LP303040` / `BMP303040`](https://www.blumoti-sz.com/pouch-cells/lp303040-303040/) | `ICP3/30/40` | `3 x 30 x 40 mm` | `>=3.4 x 30.5 x 43.3 mm` | `3.7V` (320 mAh) | [`BMP303040.step`](3d_step_models/BMP303040.step) |
| [`LP383450` / `BMP383450`](https://www.blumoti-sz.com/battery-size-finder/?q=383450) | `ICP4/34/50` | `3.8 x 34 x 50 mm` | `>=4.27 x 34.5 x 53.3 mm` | `3.7V` (720 mAh) | [`BMP383450.step`](3d_step_models/BMP383450.step) |
| [`LP303450` / `BMP303450`](https://www.blumoti-sz.com/pouch-cells/lp303450-303450/) | `ICP3/34/50` | `3 x 34 x 50 mm` | `>=3.4 x 34.5 x 53.3 mm` | `3.7V` (500 mAh) | [`BMP303450.step`](3d_step_models/BMP303450.step) |
| [`LP014545` / `BMP014545`](https://www.blumoti-sz.com/battery-size-finder/?q=014545) | `ICP1/45/45` | `1 x 45 x 45 mm` | `>=1.24 x 45.5 x 48.3 mm` | `3.7V` (155 mAh) | [`BMP014545.step`](3d_step_models/BMP014545.step) |
| [`LP014460` / `BMP014460`](https://www.blumoti-sz.com/battery-size-finder/?q=014460) | `ICP1/44/60` | `1 x 44 x 60 mm` | `>=1.24 x 44.5 x 63.3 mm` | `3.7V` (200 mAh) | [`BMP014460.step`](3d_step_models/BMP014460.step) |
| [`LP252540` / `BMP252540`](https://www.blumoti-sz.com/battery-size-finder/?q=252540) | `ICP3/25/40` | `2.5 x 25 x 40 mm` | `>=2.86 x 25.5 x 43.3 mm` | `3.7V` (250 mAh) | [`BMP252540.step`](3d_step_models/BMP252540.step) |
| [`LP302530` / `BMP302530`](https://www.blumoti-sz.com/battery-size-finder/?q=302530) | `ICP3/25/30` | `3 x 25 x 30 mm` | `>=3.4 x 25.5 x 33.3 mm` | `3.7V` (200 mAh) | [`BMP302530.step`](3d_step_models/BMP302530.step) |
| [`LP304050` / `BMP304050`](https://www.blumoti-sz.com/battery-size-finder/?q=304050) | `ICP3/40/50` | `3 x 40 x 50 mm` | `>=3.4 x 40.5 x 53.3 mm` | `3.7V` (650 mAh) | [`BMP304050.step`](3d_step_models/BMP304050.step) |
| [`LP500815` / `BMP500815`](https://www.blumoti-sz.com/pouch-cells/lp500815-500815/) | `ICP5/8/15` | `5 x 8 x 15 mm` | `>=5.62 x 8.4 x 18.3 mm` | `3.8V` (50 mAh) | [`BMP500815.step`](3d_step_models/BMP500815.step) |
| [`LP401012` / `BMP401012`](https://www.blumoti-sz.com/battery-size-finder/?q=401012) | `ICP4/10/12` | `4 x 10 x 12 mm` | `>=4.48 x 10.4 x 15.3 mm` | `3.7V` (35 mAh) | [`BMP401012.step`](3d_step_models/BMP401012.step) |
| [`LP381020` / `BMP381020`](https://www.blumoti-sz.com/battery-size-finder/?q=381020) | `ICP4/10/20` | `3.8 x 10 x 20 mm` | `>=4.27 x 10.4 x 23.3 mm` | `3.7V` (50 mAh) | [`BMP381020.step`](3d_step_models/BMP381020.step) |
| [`LP501030` / `BMP501030`](https://www.blumoti-sz.com/battery-size-finder/?q=501030) | `ICP5/10/30` | `5 x 10 x 30 mm` | `>=5.62 x 10.4 x 33.3 mm` | `3.7V` (120 mAh) | [`BMP501030.step`](3d_step_models/BMP501030.step) |
| [`LP501220` / `BMP501220`](https://www.blumoti-sz.com/battery-size-finder/?q=501220) | `ICP5/12/20` | `5 x 12 x 20 mm` | `>=5.62 x 12.4 x 23.3 mm` | `3.7V` (100 mAh) | [`BMP501220.step`](3d_step_models/BMP501220.step) |
| [`LP401230` / `BMP401230`](https://www.blumoti-sz.com/battery-size-finder/?q=401230) | `ICP4/12/30` | `4 x 12 x 30 mm` | `>=4.48 x 12.4 x 33.3 mm` | `3.7V` (120 mAh) | [`BMP401230.step`](3d_step_models/BMP401230.step) |
| [`LP501230` / `BMP501230`](https://www.blumoti-sz.com/pouch-cells/lp501230-501230/) | `ICP5/12/30` | `5 x 12 x 30 mm` | `>=5.62 x 12.4 x 33.3 mm` | `3.7V` (140 mAh) | [`BMP501230.step`](3d_step_models/BMP501230.step) |
| [`LP501240` / `BMP501240`](https://www.blumoti-sz.com/battery-size-finder/?q=501240) | `ICP5/12/40` | `5 x 12 x 40 mm` | `>=5.62 x 12.4 x 43.3 mm` | `3.7V` (300 mAh) | [`BMP501240.step`](3d_step_models/BMP501240.step) |
| [`LP350840` / `BMP350840`](https://www.blumoti-sz.com/battery-size-finder/?q=350840) | `ICP4/8/40` | `3.5 x 8 x 40 mm` | `>=3.94 x 8.4 x 43.3 mm` | `3.7V` (95 mAh) | [`BMP350840.step`](3d_step_models/BMP350840.step) |
| [`LP601230` / `BMP601230`](https://www.blumoti-sz.com/battery-size-finder/?q=601230) | `ICP6/12/30` | `6 x 12 x 30 mm` | `>=6.7 x 12.4 x 33.3 mm` | `3.7V` (200 mAh) | [`BMP601230.step`](3d_step_models/BMP601230.step) |
| [`LP301020` / `BMP301020`](https://www.blumoti-sz.com/battery-size-finder/?q=301020) | `ICP3/10/20` | `3 x 10 x 20 mm` | `>=3.4 x 10.4 x 23.3 mm` | `3.7V` (40 mAh) | [`BMP301020.step`](3d_step_models/BMP301020.step) |
| [`LP501530` / `BMP501530`](https://www.blumoti-sz.com/battery-size-finder/?q=501530) | `ICP5/15/30` | `5 x 15 x 30 mm` | `>=5.62 x 15.5 x 33.3 mm` | `3.7V` (190 mAh) | [`BMP501530.step`](3d_step_models/BMP501530.step) |
| [`LP401220` / `BMP401220`](https://www.blumoti-sz.com/battery-size-finder/?q=401220) | `ICP4/12/20` | `4 x 12 x 20 mm` | `>=4.48 x 12.4 x 23.3 mm` | `3.7V` (80 mAh) | [`BMP401220.step`](3d_step_models/BMP401220.step) |
| [`LP401525` / `BMP401525`](https://www.blumoti-sz.com/battery-size-finder/?q=401525) | `ICP4/15/25` | `4 x 15 x 25 mm` | `>=4.48 x 15.5 x 28.3 mm` | `3.7V` (190 mAh) | [`BMP401525.step`](3d_step_models/BMP401525.step) |
| [`LP402025` / `BMP402025`](https://www.blumoti-sz.com/battery-size-finder/?q=402025) | `ICP4/20/25` | `4 x 20 x 25 mm` | `>=4.48 x 20.5 x 28.3 mm` | `3.7V` (160 mAh) | [`BMP402025.step`](3d_step_models/BMP402025.step) |
| [`LP502025` / `BMP502025`](https://www.blumoti-sz.com/battery-size-finder/?q=502025) | `ICP5/20/25` | `5 x 20 x 25 mm` | `>=5.62 x 20.5 x 28.3 mm` | `3.7V` (200 mAh) | [`BMP502025.step`](3d_step_models/BMP502025.step) |
| [`LP402030` / `BMP402030`](https://www.blumoti-sz.com/pouch-cells/lp402030-402030/) | `ICP4/20/30` | `4 x 20 x 30 mm` | `>=4.48 x 20.5 x 33.3 mm` | `3.7V` (300 mAh) | [`BMP402030.step`](3d_step_models/BMP402030.step) |
| [`LP502030` / `BMP502030`](https://www.blumoti-sz.com/pouch-cells/lp502030-502030/) | `ICP5/20/30` | `5 x 20 x 30 mm` | `>=5.62 x 20.5 x 33.3 mm` | `3.7V` (330 mAh) | [`BMP502030.step`](3d_step_models/BMP502030.step) |
| [`LP602030` / `BMP602030`](https://www.blumoti-sz.com/pouch-cells/lp602030-602030/) | `ICP6/20/30` | `6 x 20 x 30 mm` | `>=6.7 x 20.5 x 33.3 mm` | `3.7V` (360 mAh) | [`BMP602030.step`](3d_step_models/BMP602030.step) |
| [`LP502040` / `BMP502040`](https://www.blumoti-sz.com/battery-size-finder/?q=502040) | `ICP5/20/40` | `5 x 20 x 40 mm` | `>=5.62 x 20.5 x 43.3 mm` | `3.7V` (400 mAh) | [`BMP502040.step`](3d_step_models/BMP502040.step) |
| [`LP602040` / `BMP602040`](https://www.blumoti-sz.com/battery-size-finder/?q=602040) | `ICP6/20/40` | `6 x 20 x 40 mm` | `>=6.7 x 20.5 x 43.3 mm` | `3.7V` (500 mAh) | [`BMP602040.step`](3d_step_models/BMP602040.step) |
| [`LP502535` / `BMP502535`](https://www.blumoti-sz.com/battery-size-finder/?q=502535) | `ICP5/25/35` | `5 x 25 x 35 mm` | `>=5.62 x 25.5 x 38.3 mm` | `3.7V` (450 mAh) | [`BMP502535.step`](3d_step_models/BMP502535.step) |
| [`LP602535` / `BMP602535`](https://www.blumoti-sz.com/battery-size-finder/?q=602535) | `ICP6/25/35` | `6 x 25 x 35 mm` | `>=6.7 x 25.5 x 38.3 mm` | `3.7V` (550 mAh) | [`BMP602535.step`](3d_step_models/BMP602535.step) |
| [`LP502540` / `BMP502540`](https://www.blumoti-sz.com/battery-size-finder/?q=502540) | `ICP5/25/40` | `5 x 25 x 40 mm` | `>=5.62 x 25.5 x 43.3 mm` | `3.7V` (550 mAh) | [`BMP502540.step`](3d_step_models/BMP502540.step) |
| [`LP802540` / `BMP802540`](https://www.blumoti-sz.com/battery-size-finder/?q=802540) | `ICP8/25/40` | `8 x 25 x 40 mm` | `>=8.86 x 25.5 x 43.3 mm` | `3.7V` (950 mAh) | [`BMP802540.step`](3d_step_models/BMP802540.step) |
| [`LP403040` / `BMP403040`](https://www.blumoti-sz.com/pouch-cells/lp403040-403040/) | `ICP4/30/40` | `4 x 30 x 40 mm` | `>=4.48 x 30.5 x 43.3 mm` | `3.7V` (500 mAh) | [`BMP403040.step`](3d_step_models/BMP403040.step) |
| [`LP503030` / `BMP503030`](https://www.blumoti-sz.com/battery-size-finder/?q=503030) | `ICP5/30/30` | `5 x 30 x 30 mm` | `>=5.62 x 30.5 x 33.3 mm` | `3.7V` (400 mAh) | [`BMP503030.step`](3d_step_models/BMP503030.step) |
| [`LP503035` / `BMP503035`](https://www.blumoti-sz.com/pouch-cells/lp503035-503035/) | `ICP5/30/35` | `5 x 30 x 35 mm` | `>=5.62 x 30.5 x 38.3 mm` | `3.7V` (550 mAh) | [`BMP503035.step`](3d_step_models/BMP503035.step) |
| [`LP503040` / `BMP503040`](https://www.blumoti-sz.com/pouch-cells/lp503040-503040/) | `ICP5/30/40` | `5 x 30 x 40 mm` | `>=5.62 x 30.5 x 43.3 mm` | `3.7V` (700 mAh) | [`BMP503040.step`](3d_step_models/BMP503040.step) |
| [`LP603040` / `BMP603040`](https://www.blumoti-sz.com/pouch-cells/lp603040-603040/) | `ICP6/30/40` | `6 x 30 x 40 mm` | `>=6.7 x 30.5 x 43.3 mm` | `3.7V` (850 mAh) | [`BMP603040.step`](3d_step_models/BMP603040.step) |
| [`LP102030` / `BMP102030`](https://www.blumoti-sz.com/battery-size-finder/?q=102030) | `ICP10/20/30` | `10 x 20 x 30 mm` | `>=11.02 x 20.5 x 33.3 mm` | `3.7V` (600 mAh) | [`BMP102030.step`](3d_step_models/BMP102030.step) |
| [`LP603048` / `BMP603048`](https://www.blumoti-sz.com/pouch-cells/lp603048-603048/) | `ICP6/30/48` | `6 x 30 x 48 mm` | `>=6.7 x 30.5 x 51.3 mm` | `3.7V` (1,000 mAh) | [`BMP603048.step`](3d_step_models/BMP603048.step) |
| [`LP803040` / `BMP803040`](https://www.blumoti-sz.com/pouch-cells/lp803040-803040/) | `ICP8/30/40` | `8 x 30 x 40 mm` | `>=8.86 x 30.5 x 43.3 mm` | `3.7V` (1,250 mAh) | [`BMP803040.step`](3d_step_models/BMP803040.step) |
| [`LP102050` / `BMP102050`](https://www.blumoti-sz.com/battery-size-finder/?q=102050) | `ICP10/20/50` | `10 x 20 x 50 mm` | `>=11.02 x 20.5 x 53.3 mm` | `3.7V` (1,100 mAh) | [`BMP102050.step`](3d_step_models/BMP102050.step) |
| [`LP703048` / `BMP703048`](https://www.blumoti-sz.com/pouch-cells/lp703048-703048/) | `ICP7/30/48` | `7 x 30 x 48 mm` | `>=7.78 x 30.5 x 51.3 mm` | `3.7V` (1,200 mAh) | [`BMP703048.step`](3d_step_models/BMP703048.step) |
| [`LP523450` / `BMP523450`](https://www.blumoti-sz.com/pouch-cells/lp523450-523450/) | `ICP6/34/50` | `5.2 x 34 x 50 mm` | `>=5.83 x 34.5 x 53.3 mm` | `3.7V` (1,200 mAh) | [`BMP523450.step`](3d_step_models/BMP523450.step) |
| [`LP603450` / `BMP603450`](https://www.blumoti-sz.com/pouch-cells/lp603450-603450/) | `ICP6/34/50` | `6 x 34 x 50 mm` | `>=6.7 x 34.5 x 53.3 mm` | `3.7V` (1,300 mAh) | [`BMP603450.step`](3d_step_models/BMP603450.step) |
| [`LP103040` / `BMP103040`](https://www.blumoti-sz.com/pouch-cells/lp103040-103040/) | `ICP10/30/40` | `10 x 30 x 40 mm` | `>=11.02 x 30.5 x 43.3 mm` | `3.7V` (1,300 mAh) | [`BMP103040.step`](3d_step_models/BMP103040.step) |
| [`LP703450` / `BMP703450`](https://www.blumoti-sz.com/pouch-cells/lp703450-703450/) | `ICP7/34/50` | `7 x 34 x 50 mm` | `>=7.78 x 34.5 x 53.3 mm` | `3.7V` (1,400 mAh) | [`BMP703450.step`](3d_step_models/BMP703450.step) |
| [`LP803450` / `BMP803450`](https://www.blumoti-sz.com/pouch-cells/lp803450-803450/) | `ICP8/34/50` | `8 x 34 x 50 mm` | `>=8.86 x 34.5 x 53.3 mm` | `3.7V` (1,850 mAh) | [`BMP803450.step`](3d_step_models/BMP803450.step) |
| [`LP903048` / `BMP903048`](https://www.blumoti-sz.com/battery-size-finder/?q=903048) | `ICP9/30/48` | `9 x 30 x 48 mm` | `>=9.94 x 30.5 x 51.3 mm` | `3.7V` (1,550 mAh) | [`BMP903048.step`](3d_step_models/BMP903048.step) |
| [`LP903450` / `BMP903450`](https://www.blumoti-sz.com/pouch-cells/lp903450-903450/) | `ICP9/34/50` | `9 x 34 x 50 mm` | `>=9.94 x 34.5 x 53.3 mm` | `3.7V` (1,800 mAh) | [`BMP903450.step`](3d_step_models/BMP903450.step) |
| [`LP103450` / `BMP103450`](https://www.blumoti-sz.com/pouch-cells/lp103450-103450/) | `ICP10/34/50` | `10 x 34 x 50 mm` | `>=11.02 x 34.5 x 53.3 mm` | `3.7V` (2,500 mAh) | [`BMP103450.step`](3d_step_models/BMP103450.step) |
| [`LP103665` / `BMP103665`](https://www.blumoti-sz.com/pouch-cells/lp103665-103665/) | `ICP10/36/65` | `10 x 36 x 65 mm` | `>=11.02 x 36.5 x 68.3 mm` | `3.7V` (3,000 mAh) | [`BMP103665.step`](3d_step_models/BMP103665.step) |
| [`LP755060` / `BMP755060`](https://www.blumoti-sz.com/pouch-cells/lp755060-755060/) | `ICP8/50/60` | `7.5 x 50 x 60 mm` | `>=8.32 x 50.5 x 63.3 mm` | `3.7V` (3,000 mAh) | [`BMP755060.step`](3d_step_models/BMP755060.step) |
| [`LP546583` / `BMP546583`](https://www.blumoti-sz.com/pouch-cells/lp546583-546583/) | `ICP6/65/83` | `5.4 x 65 x 83 mm` | `>=5.85 x 65.5 x 85.8 mm` | `3.7V` (4,800 mAh) | [`BMP546583.step`](3d_step_models/BMP546583.step) |
| [`LP606090` / `BMP606090`](https://www.blumoti-sz.com/pouch-cells/lp606090-606090/) | `ICP6/60/90` | `6 x 60 x 90 mm` | `>=6.7 x 60.5 x 93.3 mm` | `3.7V` (5,000 mAh) | [`BMP606090.step`](3d_step_models/BMP606090.step) |
| [`LP105080` / `BMP105080`](https://www.blumoti-sz.com/pouch-cells/lp105080-105080/) | `ICP10/50/80` | `10 x 50 x 80 mm` | `>=11.02 x 50.5 x 83.3 mm` | `3.7V` (5,500 mAh) | [`BMP105080.step`](3d_step_models/BMP105080.step) |
| [`LP806090` / `BMP806090`](https://www.blumoti-sz.com/pouch-cells/lp806090-806090/) | `ICP8/60/90` | `8 x 60 x 90 mm` | `>=8.86 x 60.5 x 93.3 mm` | `3.7V` (6,000 mAh) | [`BMP806090.step`](3d_step_models/BMP806090.step) |

## Manufacturing & Engineering Facilities

- **Shenzhen R&D, BMS Integration & Global Export Center**: Room 612, Bldg. A, Weidonglong Business Bldg., No. 4549 Longhua Ave., Longhua District, Shenzhen 518109, China
- **Dongguan Pouch-Cell Manufacturing Facility**: Bldg. 4, No. 235 Luoma Rd., Qingxi Town, Dongguan, Guangdong 523660, China
- **61-Model Static Size Chart & 3,231-Die Sizer**: [https://www.blumoti-sz.com/pouch-cells/](https://www.blumoti-sz.com/pouch-cells/) | [https://www.blumoti-sz.com/battery-size-finder/](https://www.blumoti-sz.com/battery-size-finder/)
- **1-20 Pc Prototype & 24-Hour Engineering RFQ Portal**: [https://www.blumoti-sz.com/contact-quote/](https://www.blumoti-sz.com/contact-quote/) (`engineering@blumoti-sz.com`)

## License

Released under **Creative Commons Attribution 4.0 International (CC-BY-4.0)** — free to embed in commercial and open-source KiCad, Altium Designer, SolidWorks, and Fusion 360 hardware projects.
