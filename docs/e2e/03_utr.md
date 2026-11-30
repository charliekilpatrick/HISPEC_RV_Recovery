# UTR

Put the same Doppler-shifted spectrum through a noiseless up-the-ramp
exposure, apply pixel calibrations in Stages 0-2, and recover the RV with
`StellarRVPrimitive`.

The template, fiber, inject grid, both line lists, and `StellarRVPrimitive`
arguments are the same as the [native L2](01_native_l2.md) test. The LFC
wavelength solution is the same pre-derived comb fit as the
[rate map](02_rate_map.md) test. The fiber flat is an extracted
1000 K blackbody. Poisson noise is off. The ramp has 10 reads.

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

1. Derive the LFC wavelength solution once, as on the rate-map page, and
   build the extracted blackbody fiber flat. The ccfopt list is the native
   L2 list.
2. Build the RV = 0 ramp and run Stage 0, to fix the Stage 1 calibrations.
3. For each injected RV, build the ramp and run Stage 0 to an L0 rate image.
4. Box-extract and blaze-correct with the calibrations from step 1.
5. Run `StellarRVPrimitive` for the original list and for the ccfopt list.

The per-trial working directory is deleted after the RV is recorded. The LFC
solution and the fiber flat are kept.

## Recovery

| Line list | $\mu$ (cm/s) | $\sigma$ (cm/s) |
|-----------|-----------------:|--------------------:|
| Original | 2281.35 | 499.85 |
| ccfopt | 2052.00 | 367.12 |

At inject = 0 the original-list bias is 1946.91 cm/s, close to the rate-map
value of 1957.92 cm/s. Across the grid the scatter is larger than on the
rate-map path. The ccfopt list is the native L2 line list, so its bias at
inject = 0 is 2053.84 cm/s rather than zero.

![UTR residual for both line lists](../../assets/plots/e2e_utr_rv.png)

## Code

| Piece | Location in `HISPEC_DRP` |
|-------|--------------------------|
| Ramp through both line lists | `hispecdrp/simulations/e2e_line_list_rv.py` |
| Ramp and pixel calibrations | `hispecdrp/simulations/simulate_up_the_ramp.py` |
| LFC solution | `hispecdrp/simulations/rv_step_diagnostics.py` (`derive_lfc_wavesol`) |
