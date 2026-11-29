# UTR

Put the same Doppler-shifted spectrum through a noiseless up-the-ramp
exposure, apply pixel calibrations in Stages 0-2, and recover the RV with
`StellarRVPrimitive`.

The template, fiber, inject grid, line lists, LFC wavelength solution, and
simulated fiber flat are the same as the [rate map](02_rate_map.md) test.
Poisson noise is off. The ramp has 10 reads.

## Setup

The ramp is built from the native rate map of the shifted template. Pixel
calibrations are simulated, not taken from KOA masters. The maps are DQ,
saturation, gain, read noise, bias, dark, and detector flat.

Stage 0 initializes DQ, checks saturation, fits the ramp (`jwst_likely`),
subtracts the dark, and applies the gain and detector flat. Bias subtraction
and the nonlinearity correction are left off. Jump detection is off.

Stage 1 box-extracts with the LFC wavelength solution and the simulated fiber
flat. Stage 2 blaze-corrects with that flat. `StellarRVPrimitive` then runs
once per line list.

## Reduction

1. Paint the shifted template and build the ramp plus pixel calibrations.
2. Run Stage 0 to an L0 rate image.
3. Box-extract and blaze-correct, as on the rate-map page.
4. Run `StellarRVPrimitive` for the original list and for the ccfopt list.

The per-trial working directory is deleted after the RV is recorded. The LFC
solution and the fiber flat are kept.

## Recovery

| Line list | Mean bias (m/s) | Std of Delta (m/s) |
|-----------|----------------:|-------------------:|
| Original | 1371 | 379 |
| ccfopt | 1130 | 275 |

Bryson's figure does not include a UTR path. Against his L0 to Stage 1
numbers (scatter 30 cm/s original, 9.4 cm/s after a correction measured on
that spectrum), this scatter is about a thousand times larger. The ccfopt
list, built on the native L2, lowers the mean by about 240 m/s and the
scatter of Delta from 379 m/s to 275 m/s. It does not bring either quantity
to centimeters per second.

The UTR mean is smaller than the rate-map mean (about 1.1-1.4 km/s rather
than about 3 km/s) and the two line lists move together across the inject
grid. The offset is still the LFC wavelength solution and the simulated
blaze, not the choice of line list.

![UTR residual for both line lists](../../assets/plots/e2e_utr_rv.png)

## Code

| Piece | Location in `HISPEC_DRP` |
|-------|--------------------------|
| Ramp through both line lists | `hispecdrp/simulations/e2e_line_list_rv.py` |
| Ramp and pixel calibrations | `hispecdrp/simulations/simulate_up_the_ramp.py` |
| LFC solution | `hispecdrp/simulations/rv_step_diagnostics.py` (`derive_lfc_wavesol`) |
