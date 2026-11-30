# UTR

Put the same Doppler-shifted spectrum through a noiseless up-the-ramp
exposure, apply pixel calibrations in Stages 0-2, and recover the RV with
`StellarRVPrimitive`.

The template, fiber, inject grid, the original line list, and
`StellarRVPrimitive` arguments are the same as the
[native L2](01_native_l2.md) test. The ccfopt file is a separate list,
rezeroed on this path's Stage 0-2 spectrum at inject = 0. It has 714
lines. The LFC
wavelength solution is the same pre-derived comb fit as the
[rate map](02_rate_map.md) test. The fiber flat is an extracted
1000 K blackbody. Poisson noise, read noise, and dark are off. The ramp
has 10 reads and is stored as float.

## Setup

The ramp is built from the native rate map of the shifted template. Pixel
calibrations are simulated, not taken from KOA masters, and the same models
are reused for every injected RV. The detector flat is identically 1, the
dark is 0, the read noise and kTC noise are 0, and the forward nonlinearity
is the identity. Digitizing to uint16 is off, and the ramp is not clipped
to that range.

The default saturation reference is still the 16-bit full well, 65535
counts. With 1.7 s groups this spectrum crosses that value on the second
read, at 37962 e/s, and the slope fit then drops the PSF cores. The
reference used here is $2^{24}$ counts, above the peak of the float ramp.
The nonlinearity correction is left off for the same reason: its validity
ceiling is the 16-bit full well, and the forward ramp is already linear.

Stage 0 initializes DQ, checks saturation, fits the ramp (`jwst_likely`),
subtracts the dark, and applies the gain and detector flat. Bias
subtraction is left off: the bias is a constant pedestal and does not
change the slope. Jump detection is off.

Stage 1 box-extracts with the LFC wavelength solution. Stage 2 blaze-corrects
with the same-extraction fiber flat. `StellarRVPrimitive` then runs once per
line list.

## Reduction

1. Derive the LFC wavelength solution once, as on the rate-map page, and
   build the extracted blackbody fiber flat. Build the ccfopt list on the
   full RV = 0 reduction: each seed line is shifted until its own CCF is
   at 0.
2. Build the RV = 0 ramp and run Stage 0, to fix the Stage 1 calibrations.
3. For each injected RV, build the ramp and run Stage 0 to an L0 rate image.
4. Box-extract and blaze-correct with the calibrations from step 1.
5. Run `StellarRVPrimitive` for the original list and for the ccfopt list.

The per-trial working directory is deleted after the RV is recorded. The LFC
solution and the fiber flat are kept.

## Recovery

| Line list | $\mu$ (cm/s) | $\sigma$ (cm/s) |
|-----------|-----------------:|--------------------:|
| Original | 2115.95 | 81.80 |
| ccfopt | -0.14 | 40.91 |

The same pre-derived LFC wavelengths and blackbody flat are used at every
injected RV. At inject = 0 the ccfopt bias is 0.00 cm/s, because each line
was zeroed on that spectrum, and the original-list bias is 1933.97 cm/s.
$\sigma$ is the change in the Gaussian centroid as the lines move across
a pixel.

![UTR residual for both line lists](../../assets/plots/e2e_utr_rv.png)

## Code

| Piece | Location in `HISPEC_DRP` |
|-------|--------------------------|
| Ramp, fiber flat, and both line lists | `hispecdrp/simulations/e2e_line_list_rv.py` |
| Ramp and pixel calibrations | `hispecdrp/simulations/simulate_up_the_ramp.py` |
| LFC solution | `hispecdrp/simulations/rv_step_diagnostics.py` (`derive_lfc_wavesol`) |
