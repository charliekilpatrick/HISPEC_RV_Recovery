# Rate map

Paint the Doppler-shifted BT-Settl spectrum onto a native rate map, build a
fiber flat from that same extraction, derive the wavelength solution from a
simulated LFC, box-extract, blaze-correct, and recover the RV with
`StellarRVPrimitive`.

The template, fiber, inject grid, original line list, and `StellarRVPrimitive`
arguments are the same as the [native L2](01_native_l2.md) test. The ccfopt
list is the smooth per-order correction in the [overview](../00_overview.md),
measured on this path's RV = 0 spectrum. Each kept line is a tophat whose
width is the local LFC Gaussian FWHM.

## Setup

The science image is a native rate map (`prf_convolution`, blaze on) of the
shifted template.

`SpecExtract` reverses the spectral axis after the box sum
(`reverse_spectral_axis` = true). The wavelength solution attached to that
spectrum has to be in the same pixel order. `geometric_hdf_wavesol` flips the
deposit-inverse grid so `WAVE[i]` is the wavelength of the extracted flux at
pixel `i`. The simulated LFC is painted on fiber 1, extracted the same way,
and `ProcessLFCPipeline` fits `lfc_wavesol` starting from that flipped grid.
The fitted comb centroids land 0.022 px from the geometric pixel of the
catalog line. The Chebyshev WAVE differs from the native L2 wavelength grid
by a median of 16 m/s.

The fiber flat is a 1000 K blackbody painted with the same PRF and blaze and
extracted with the science traces and aperture (8 pixels). Blaze correction
divides by that flat.

## Reduction

1. Derive the LFC wavelength solution and the Gaussian LSF once.
2. Paint the RV = 0 template, build the flat, extract, and build the smooth
   ccfopt mask on that spectrum.
3. Paint each injected RV to a native rate map.
4. Wrap the rate map as an L0. There is no ramp and no Stage 0.
5. Box-extract and blaze-correct with the flat from step 2.
6. Run `StellarRVPrimitive` twice, once per line list.

## Recovery

| Line list | Mean bias (cm/s) | Std of Delta (cm/s) |
|-----------|-----------------:|--------------------:|
| Original | 2105.99 | 85.01 |
| ccfopt | 0.76 | 40.95 |

The extracted wavelength labels are not the source of the original-list mean.
On the geometric grid, which matches the native L2 wavelengths to
2\times10^{-7} m/s, the same rate map with an identity flat still recovers an
original-list bias of 2168.59 cm/s at RV = 0. The native spectrum on that
grid recovers 108.72 cm/s. The rate map multiplies the template by the blaze
and convolves it with the instrument PSF before the box sum. Extraction
returns that broadened profile. Dividing by the matched flat changes the
RV = 0 bias from 2168.59 cm/s to 1957.92 cm/s, so the blaze slope is a small
piece of the offset. The rest is the PSF-convolved line shape. The ccfopt
mask uses that LSF as the line width and a smooth wavelength zero point, so
the Gaussian centroid is fit to a profile with the extracted line's width
and the correction does not follow one pixel phase.

![Rate-map residual for both line lists](../../assets/plots/e2e_rate_map_rv.png)

## Code

| Piece | Location in `HISPEC_DRP` |
|-------|--------------------------|
| LFC solution, fiber flat, both line lists | `hispecdrp/simulations/e2e_line_list_rv.py` |
| LFC fit | `hispecdrp/simulations/rv_step_diagnostics.py` (`derive_lfc_wavesol`) |
| Flipped geometric WAVE, extraction, blaze | `hispecdrp/simulations/ideal_spectrum_rv.py` |
