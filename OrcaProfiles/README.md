# OrcaSlicer for Anycubic Vyper

Oppsett og kalibrering for en umodifisert Vyper (Bowden, stock hotend) i OrcaSlicer 2.5.3.

## Filer

| Fil                                  | Innhold                                                     |
|--------------------------------------|-------------------------------------------------------------|
| `Vyper 0.4 - Espen.json`             | Printerpreset (start/slutt G-kode, E-jerk)                  |
| `addnorth PETG Economy @Vyper.json`  | Filamentpreset, kalibrert                                   |
| `calibration-checklist.md`           | Sjekkliste for kalibrering av nytt filament (engelsk)       |

Prosess: systemprofilen `0.20mm Standard @Anycubic Vyper`, uten endringer.

## Import

1. Legg til printeren Anycubic Vyper (0.4 nozzle) i Orca, så systemprofilene finnes.
   Presetene arver fra `Anycubic Vyper 0.4 nozzle` og `Generic PETG @Anycubic`.
2. File > Import > Import Configs, velg JSON-filene.

## Firmware

Vyper CE 6.2.2 (Marlin 2.1.2.1), build `vyper-6.2.2[LA+CJ+IS]`:

- LA: Linear Advance (pressure advance), settes per filament med `M900 K`
- CJ: Classic Jerk
- IS: Input Shaping, standard X 51,5 Hz og Y 74,5 Hz (damping 0,10)
- Stock mainboard, Z homes med de optiske Z-sensorene

Kilde: https://github.com/rommulaner/Anycubic_Vyper_MB_CE_6.2

G-kode-type i Orca: Marlin 2.

## Start G-kode

Rekkefølge:

1. Home XY, deretter Z
2. Senga varmes, dysa står på 150 °C (for kald til å renne)
3. Når senga er 10 °C under mål, varmes dysa til første lag-temperatur
4. Venter på seng og dyse, purge 25 mm langs forkanten (Y5), retract 1 mm og wipe

Purgen starter utenfor plata i forkant. Det som henger på dysa blir igjen når dyse og plate møtes.

`G92 E0` ligger i "Before layer change G-code" fordi Orca bruker relativ E.

## Slutt G-kode

Anycubic-profilen løftet dysa 30 mm rett opp fra siste vegg, og dro med seg en lang streng.
Nå (som Curas Creality-profil):

1. Varme og vifte av
2. Retract 2 mm ekstra og løft 0,2 mm
3. Flytt 5 mm sidelengs, så strengen ryker
4. Løft til siste lag + 30 mm og vis frem printen

Det henger fortsatt ca. 10 mm "grisehale" på dysa etter printen. Det er PETG som renner mens dysa kjøles.
5 mm ekstra retract ga samme hale, så 2 mm er beholdt. Purgen i startkoden skraper halen av.

## E-jerk og Linear Advance

Anycubic-profilen i Orca sender `M205 E5`. Med Linear Advance begrenser Marlin
akselerasjonen på hver ekstruderende bevegelse til

    maks akselerasjon = E-jerk / (K x filament-mm per mm bevegelse)

For en 0,4 x 0,2 mm vegg er forholdet ca. 0,0285, så med K 1,32:

| E-jerk | Maks akselerasjon (mm/s²) |
|-------:|--------------------------:|
|      5 |                       133 |
|     14 |                       372 |

Med E-jerk 5 tok printene over dobbelt så lang tid som Orca beregnet. E-jerk er satt til 14
i printerpresetet (firmwarens `DEFAULT_EJERK` for Classic Jerk). Etterpå var en print ca. 11 % over estimatet.

## Kalibrering: addnorth PETG Economy

| Innstilling                         |   Verdi | Test                                          |
|-------------------------------------|--------:|-----------------------------------------------|
| Dysetemperatur (°C)                 |     250 | Temperaturtårn\*                              |
| Første lag (°C)                     |     255 |                                               |
| Seng (°C)                           |      80 |                                               |
| Flow ratio                          |    0,96 | YOLO (Recommended), +0,01 jevnest             |
| Pressure advance (K)                |    1,32 | To tårn: 0 til 1 og 1 til 2, steg 0,02        |
| Retraksjon (mm)                     |     2,0 | Tårn 1 til 5 mm, stringing økte fra 2,4 mm    |
| Retraksjonshastighet inn/ut (mm/s)  | 30 / 30 | Mindre stringing enn 40 / 40                  |

\* 255 °C ga dobbelt så mye stringing, fra 245 °C ble lagbindingen svakere.

PA: hjørnene var skarpest ved K 1,38, men sømmen ble dårlig fra K 1,34. Valgt K 1,32,
høyeste verdi med god søm.

Retraksjon: med Linear Advance trengs mindre retraksjon på Bowden. Standard 3 mm ga mer stringing.

Små hår som gjenstår kan brennes bort med varmepistol.

## Skjermen viser Z -0,37 etter homing

Ikke en feil. Z settes til 0 når endestoppene utløses, deretter slås bed-mesh på
(`ENABLE_LEVELING_AFTER_G28`) og posisjonen regnes om med mesh-verdien der hodet står
(X -1, Y -6,4). Skjermen viser 0 minus mesh-verdien i det hjørnet.

Linear Adv. på skjermen viser firmwarens standard 0,20 til `M900 K` kommer etter purgen.
