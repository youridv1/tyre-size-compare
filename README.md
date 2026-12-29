# Tyre Size Compare

A small single-page web app for comparing car tyre sizes. Enter your current
tyre and a size you're considering, and it instantly shows how much the switch
changes the rolling diameter, circumference and how your speedometer would be
off — then suggests other tyre sizes that come *closer* to your current
diameter, optionally limited to a specific wheel size or width range.

## Screenshot

![Tyre Size Compare](screenshot.jpg)

*Comparing 205/55R16 with 215/55R16: +1.7% diameter (632 → 643 mm), the
speedometer reads 1.7% slow, and 225/50R16 is flagged as the closest
alternative at −0.1% — every suggestion is a tyre size that actually exists.*

## Usage

No installation, no build step, no dependencies — just open
`tyre-size-compare.html` in any modern browser (or serve the folder, e.g.
`python -m http.server`).

1. Enter **width (mm)**, **aspect ratio (%)** and **rim diameter (inch)** for
   your current tyres.
2. Enter the same three values for the size you want to switch to.
3. The result cards update live as you type:
   - **Diameter change** — percentage change in overall tyre diameter, with the
     mm figures.
   - **Circumference change** — percentage change in rolling circumference,
     shown in metres.
   - **Speedo error** — how much the speedometer will misread (a taller tyre
     makes it under-read; at 100 km/h the odometer is off by that percentage).
   - **Height difference** — absolute clearance change in cm, per tyre and per
     side.
4. The **alternatives table** lists up to eight sizes with a smaller diameter
   change than your target, closest first. Suggestions are limited to **real
   car tyre sizes**: widths run 145–335 mm in steps of 10 (so 205 and 215
   exist, but 200 and 210 do not). If you enter a width that doesn't exist,
   the app warns you and points to the closest real sizes.
5. The optional **search filter** lets you restrict suggestions to a specific
   **wheel size** (blank = your current rim) and/or a **width range** (±mm
   around your current width, blank = ±40 mm). Suggestions on a different
   wheel are labelled with their rim size.

Results are colour-coded: green ≤ ±2%, yellow ≤ ±5%, red beyond that.

## The maths

- Diameter = rim + 2 × sidewall, where sidewall = width × aspect%.
- Circumference ≈ π × diameter, so circumference change equals diameter change.
- Speedo error = (old diameter / new diameter − 1) × 100%.

## Caveats

The tool only does the maths. Before switching, check legal clearance
(fender/suspension), rim-width compatibility, and any manufacturer or
insurance requirements for your car.

## License

Do whatever you like with it.