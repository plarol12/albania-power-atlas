# Albania power atlas

Interactive map of Albania's electricity system: https://plarol12.github.io/albania-power-atlas/

It shows the 220 and 400 kV grid, power plants, hourly generation and load for 20 to 26 December 2026, day-ahead prices through 29 December, and simulated line flows. The page is a snapshot and does not update itself.

Line flows come from a DC power-flow model, not measurements. The hourly feed itemises about 60% of load; a slider on the page sets how the rest is split between unlisted plants and imports.

## Data

- Hourly load and generation: ENTSO-E Transparency Platform via World Power Monitor, CC BY 4.0
- Prices: ALPEX
- Quarterly balance: INSTAT
- Plants: ERE annual report 2025, powerplantmatching
- Grid routes: GridKit extract of the ENTSO-E map, in PyPSA-Eur
- Boundaries: geoBoundaries, Natural Earth

Inspired by StromAtlas for Germany. Built with Claude.
