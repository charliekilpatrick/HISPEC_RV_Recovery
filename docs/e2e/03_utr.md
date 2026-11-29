# UTR

Put the same Doppler-shifted spectrum through a noiseless up-the-ramp
exposure, apply pixel calibrations in Stages 0-2, and recover the RV with
`StellarRVPrimitive`.

The template, fiber, inject grid, original line list, and `StellarRVPrimitive`
arguments are the same as the [native L2](01_native_l2.md) test. The LFC
wavelength solution, the LSF, and the fiber flat are the same as the
[rate map](02_rate_map.md) test. The ccfopt list is the same smooth
LSF-width correction, measured on this path's RV = 0 spectrum. Poisson noise
is off. The ramp has 10 reads.

## Setup

The ramp is built from the native rate map of the shifted template. Pixel
calibrations are simulated, not taken from KOA masters, and the same models
are reused for every injected RV. The detector flat is identically 1, the
dark is 0, the read noise and kTC noise are 0, and the forward nonlinearity
is the identity. The ramp is kept in floating point.

Stage 0 initializes DQ, checks saturation, fits the ramp (`jwst_likely`),
subtracts the dark, applies the gain and detector flat, and runs the
nonlinearity correction. That correction is the inverse of the identity, so
it does not move the rate. Bias subtraction is left off: the bias is a
constant pedestal and does not change the slope. Jump detection is off.

Stage 1 box-extracts with the LFC wavelength solution. Stage 2 blaze-corrects
with the same-extraction fiber flat. `StellarRVPrimitive` then runs once per
line list.

## Reduction

1. Derive the LFC wavelength solution, the Gaussian LSF, and the fiber flat
   once, as on the rate-map page.
2. Build the RV = 0 ramp, run Stage 0, extract, and build the smooth ccfopt
   mask on that spectrum.
3. For each injected RV, build the ramp and run Stage 0 to an L0 rate image.
4. Box-extract and blaze-correct with the calibrations from step 1.
5. Run `StellarRVPrimitive` for the original list and for the ccfopt list.

The per-trial working directory is deleted after the RV is recorded. The LFC
solution and the fiber flat are kept.

## Recovery

| Line list | Mean bias (cm/s) | Std of Delta (cm/s) |
|-----------|-----------------:|--------------------:|
| Original | 1789.44 | 1849.75 |
| ccfopt | -145.41 | 8738.59 |

With the flat, dark, and nonlinearity closed, Stage 0 returns the painted
rate. The remaining offset is the same PSF line shape as the rate-map path,
and the ccfopt list is the same kind of smooth LSF-width correction.

![UTR residual for both line lists](../../assets/plots/e2e_utr_rv.png)

## Code

| Piece | Location in `HISPEC_DRP` |
|-------|--------------------------|
| Ramp through both line lists | `hispecdrp/simulations/e2e_line_list_rv.py` |
| Ramp and pixel calibrations | `hispecdrp/simulations/simulate_up_the_ramp.py` |
| LFC solution | `hispecdrp/simulations/rv_step_diagnostics.py` (`derive_lfc_wavesol`) |
