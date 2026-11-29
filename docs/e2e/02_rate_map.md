# Rate map

Paint the Doppler-shifted BT-Settl spectrum onto a native rate map, build a
simulated fiber flat, derive the wavelength solution from a simulated LFC,
box-extract, blaze-correct, and recover the RV with `StellarRVPrimitive`.

The template, fiber, inject grid, and the two line lists are the same as the
[native L2](01_native_l2.md) test. Both lists are fit on each extracted
spectrum.

## Setup

The science image is a native rate map (`prf_convolution`) of the shifted
template. The fiber flat is the simulated whitelight flat from the Stage-1
calibration (`fiberflat_mode` = `sim_hdf`). Blaze correction uses that flat.

The wavelength solution is not the geometric HDF WAVE. A simulated LFC is
painted on fiber 1 and `ProcessLFCPipeline` fits `lfc_wavesol`. That product
is the wavelength solution for the science extraction. This run has 3881
comb lines and a WAVE array of 39 orders by 4096 pixels.

## Reduction

1. Derive the LFC wavelength solution once.
2. Paint the shifted template to a native rate map.
3. Build Stage-1 traces and the simulated fiber flat. Reuse them for every injected RV.
4. Wrap the rate map as an L0. There is no ramp and no Stage 0.
5. Box-extract (aperture 8 pixels) and blaze-correct with the fiber flat.
6. Run `StellarRVPrimitive` twice, once per line list, with the same arguments as the native L2 test.

## Recovery

| Line list | Mean bias (m/s) | Std of Delta (m/s) |
|-----------|----------------:|-------------------:|
| Original | 3394 | 216 |
| ccfopt | 2932 | 341 |

This is not the centimeter-per-second result in Bryson's L0 to Stage 1
summary. His original list has mean -227 cm/s and scatter 30 cm/s. His list
corrected on the extracted spectrum has mean -10.3 cm/s and scatter 9.4 cm/s.

Here the ccfopt list, which was built on the native L2, does not remove the
offset. Both lists sit near +3 km/s. The scatter of Delta is a few hundred
meters per second.

Two checks at RV = 0 separate the pieces. With the geometric HDF WAVE and an
identity fiber flat, the bias is still +301 m/s (original) and +431 m/s
(ccfopt). Replacing that WAVE with the LFC solution, or dividing by the
simulated fiber flat, moves the bias by additional kilometers per second.
The LFC centroids themselves miss the geometric wavelength of the assigned
comb line by a median of 8 pixels, and the Chebyshev WAVE stored by
`lfc_wavesol` does not pass through those centroids.

![Rate-map residual for both line lists](../../assets/plots/e2e_rate_map_rv.png)

## Code

| Piece | Location in `HISPEC_DRP` |
|-------|--------------------------|
| LFC solution, fiber flat, both line lists | `hispecdrp/simulations/e2e_line_list_rv.py` |
| LFC fit | `hispecdrp/simulations/rv_step_diagnostics.py` (`derive_lfc_wavesol`) |
| Rate map, extraction, blaze | `hispecdrp/simulations/ideal_spectrum_rv.py` |
