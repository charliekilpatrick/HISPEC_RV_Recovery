# Native L2

Inject a radial velocity into the BT-Settl lte040 template, paint the shifted
spectrum onto the native BSPEC L2 wavelength grid, and recover it with
`StellarRVPrimitive`. This path does not build a detector image.

Two line lists are recovered from the same spectrum.

1. The original list is the packaged depth-weighted delta mask
   (`lte040.0-4.5-0.0a+0.0.BT-Settl.spec.7.delta.mas`, 6857 lines).
2. The bias-corrected list is the packaged ccfopt mask
   (`lte040.0-4.5-0.0a+0.0.BT-Settl.spec.7.ccfopt.delta.mas`, 887 lines).

## Setup

The template is BT-Settl `lte040.0-4.5-0.0a+0.0.BT-Settl.spec.7` (4000 K).
The spectrograph is BSPEC, fiber 1. `build_l2` Doppler-shifts the template
and paints it onto the detector wavelength grid.

`StellarRVPrimitive` returns the fiber-average RV. Every finite line is kept
(`outlier_sigma` = $10^{30}$).

Injected RV runs from 0 km/s to 50 km/s in steps of 10 km/s (6 trials).

## StellarRV arguments

`StellarRVPrimitive` runs `ccf_line_mask`. The search grid is centered on the
injected RV. The centroid is the line-mask Gaussian fit.

| Argument | Value |
|----------|------:|
| `v_step_coarse` | 10 m/s |
| `v_half_window` | 20000 m/s |
| `mask_ccf_pixel_interp_order` | 3 (Lanczos-3) |
| `window_line_by_line` | true |
| `window_size_um` | $5.65\times 10^{-5}$ um |
| `outlier_sigma` | $10^{30}$ |
| `ccf_input_velocity` | injected RV |

## Recovery

Bias is the fiber-average RV minus the injected RV. Delta subtracts the bias
at 0 km/s, so the standard deviation of Delta is the scatter around that
zero point. It is the same number as the standard deviation of the bias.

| Line list | Mean bias (cm/s) | Std of Delta (cm/s) |
|-----------|-----------------:|--------------------:|
| Original | 95.4 | 24.8 |
| ccfopt | 1.37 | 4.70 |

The ccfopt list removes the ~1 m/s offset of the original list and cuts the
scatter of Delta by about a factor of five.

Bryson's L1 summary, from a spline CCF and an LFC wavelength solution, is
the same pattern at a smaller scatter. His original list has mean -206 cm/s
and scatter 12.4 cm/s. His list corrected on L1 has mean -0.53 cm/s and
scatter 2.51 cm/s. Our ccfopt mean (1.4 cm/s) is close to his corrected mean.
Our scatter is about twice his, on a 6-point grid and with a Gaussian
centroid rather than a spline CCF. The sign of the original-list offset is
not the same.

![Native L2 residual for both line lists](../../assets/plots/e2e_native_l2_rv.png)

## Code

| Piece | Location in `HISPEC_DRP` |
|-------|--------------------------|
| Both line lists on one L2 | `hispecdrp/simulations/e2e_line_list_rv.py` |
| Paint | `hispecdrp/simulations/spectra.py` (`build_l2`) |
| `StellarRVPrimitive` call | `hispecdrp/simulations/spectra.py` (`recover_stellar_rv`) |
