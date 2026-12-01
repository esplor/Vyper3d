# Filament calibration checklist (Vyper, OrcaSlicer 2.5.3)

Run the steps in this order. Each step builds on the values from the step before.

## 0. Before you start
- [ ] Create the filament preset `<Brand> <Material> @Vyper`, inheriting `Generic <Material> @Anycubic`
- [ ] Fill in the vendor data: nozzle temperature range, bed temperature, max volumetric speed
- [ ] Select the new preset in Orca before every calibration
- [ ] After slicing a test, export the G-code and check `; filament_settings_id` at the end of the file
- [ ] An asterisk on the preset during a calibration is expected (Orca changes values for the
      test, e.g. `slow_down_layer_time`). Do NOT save it
- [ ] Close Orca before editing preset JSON on disk; restart Orca afterwards

## 1. Temperature tower
- [ ] Calibration > Temperature, range around the vendor's recommended temperature
- [ ] Look for: least stringing vs. good layer bonding (layers fusing, no splitting)
- [ ] Set `nozzle_temperature` (and initial layer, e.g. +5 °C)

## 2. Flow ratio
- [ ] Calibration > Flow ratio > **YOLO (Recommended)**, pattern **Archimedean Chords**
- [ ] Feel the top surfaces; pick the smoothest block
- [ ] New value = current flow ratio + block modifier (YOLO adds, it does not multiply)
- [ ] Set `filament_flow_ratio`

Block layout on the plate (Anycubic logo at the bottom):

| Row    |     1 |     2 |     3 |     4 |
|--------|------:|------:|------:|------:|
| Top    | +0.02 | +0.03 | +0.04 | +0.05 |
| Middle | +0.01 |     0 | -0.01 | -0.02 |
| Bottom |  none | -0.05 | -0.04 | -0.03 |

## 3. Pressure advance (Linear Advance)
- [ ] Calibration > Pressure advance > **Bowden**, method **Tower**
- [ ] First run: start 0, end 1, step 0.02 (Orca's Bowden default, 51 mm tall)
- [ ] If the best area is at the very top, run again with start 1, end 2, step 0.02
- [ ] K = start + 0.02 x (whole mm of height); K changes at x.2 mm
- [ ] Look for: sharp corners (no bulging, no gaps after corners) and a thin, even seam
- [ ] If corners and seam disagree, pick the highest K where the seam is still good
- [ ] Set `enable_pressure_advance` = 1 and `pressure_advance` = K
- [ ] Verify: slice a normal model, check for `M900 K<value>` before the first layer

## 4. Retraction
- [ ] Calibration > Retraction: start 1, end 5, step 0.2 (21.4 mm tall)
- [ ] Length = start + step x (whole mm above 0.4 mm)
- [ ] Look for: the LOWEST height where stringing disappears (long retraction on Bowden
      wears the filament and can cause blobs)
- [ ] Retraction lives in the printer preset (3 mm at 40 mm/s). For a filament-specific
      value, set `filament_retraction_length` in the filament preset
- [ ] If stringing remains, lower `filament_retraction_speed` and
      `filament_deretraction_speed` (PETG: 30 mm/s gave less stringing than 40)

## 5. Optional
- [ ] Max volumetric speed, if printing fast
- [ ] Input shaping (printer, not filament; only needed once)

## Results so far

| Filament                     | Temp (°C) | Flow ratio |   PA | Retraction (mm) |
|------------------------------|----------:|-----------:|-----:|----------------:|
| addnorth PETG Economy @Vyper |       250 |       0.96 | 1.32 |             2.0 |
