# Rate map

Paint the Doppler-shifted BT-Settl spectrum onto a native rate map, derive
the wavelength solution from a simulated LFC, box-extract, convert the
photon rate to the template flux density used by the native L2, and recover
the RV with `StellarRVPrimitive`.

The template, fiber, inject grid, the original line list, and
`StellarRVPrimitive` arguments are the same as the
[native L2](01_native_l2.md) test. The ccfopt file is a separate list,
rezeroed on this path's flux-calibrated spectrum at inject = 0. It has 726
lines.

## Setup

The science image is a native rate map (`prf_convolution`, blaze on) of the
shifted template.

`SpecExtract` reverses the spectral axis after the box sum
(`reverse_spectral_axis` = true). The wavelength solution attached to that
spectrum has to be in the same pixel order. `geometric_hdf_wavesol` flips the
deposit-inverse grid so `WAVE[i]` is the wavelength of the extracted flux at
pixel `i`. One simulated LFC is painted on fiber 1, extracted the same way,
and `ProcessLFCPipeline` fits `lfc_wavesol` starting from that flipped grid.
That fit is done before any stellar spectrum is painted, saved once, and
attached to every stellar spectrum in this test. The fitted comb centroids
land 0.022 px from the geometric pixel of the catalog line. The Chebyshev
WAVE differs from the native L2 wavelength grid by a median of 16 m/s. That
offset is the PSF centroid relative to the deposit coordinate.

The fiber flat is unity, so the blaze step leaves the box sum in photons
per second. The sum is then divided by the echelle blaze, the pixel
wavelength width, and the fraction of the PSF inside the aperture (median
0.9912). The photon rate is converted back to
erg s$^{-1}$ cm$^{-2}$ A$^{-1}$ and divided by the telescope area and by
the J = 3.05 AB scale ($5.121\times 10^{6}$) that the rate-map paint
applies and `build_l2` does not. On the RV = 0 image the calibrated
spectrum matches the LSF-broadened native L2 to a median of 0.035% in
absolute flux, and the flux level is 1.0001. The unsmeared native L2, the
spectrum the native-L2 page sends to the CCF, differs by 0.099% because
the extracted lines keep the instrument PSF.

## Reduction

1. Derive the LFC wavelength solution once, before painting any stellar
   spectrum. Build the ccfopt list on the flux-calibrated RV = 0 spectrum:
   each seed line is shifted until its own CCF is at 0.
2. Paint each injected RV to a native rate map.
3. Wrap the rate map as an L0. There is no ramp and no Stage 0.
4. Box-extract and blaze-correct. Attach the LFC solution from step 1. The
   fiber flat is unity.
5. Convert the box sum to the native L2 flux density.
6. Run `StellarRVPrimitive` twice, once per line list.

## Recovery

| Line list | $\mu$ (cm/s) | $\sigma$ (cm/s) |
|-----------|-----------------:|--------------------:|
| Original | 1961.36 | 43.59 |
| ccfopt | 5.59 | 5.42 |

The same pre-derived LFC wavelengths are attached at every injected RV. At
inject = 0 the ccfopt bias is 0.00 cm/s, because each line was zeroed on
that spectrum, and the original-list bias is 1901.43 cm/s. The original
list still carries the zero point set by weighting lines with the
calibrated flux. $\sigma$ is the change in the Gaussian centroid
as the lines move across a pixel.

![Rate-map residual for both line lists](../../assets/plots/e2e_rate_map_residual.png)

## Code

| Piece | Location in `HISPEC_DRP` |
|-------|--------------------------|
| LFC solution, flux calibration, both line lists | `hispecdrp/simulations/e2e_line_list_rv.py` |
| LFC fit | `hispecdrp/simulations/rv_step_diagnostics.py` (`derive_lfc_wavesol`) |
| Flipped geometric WAVE, extraction, flux calibration | `hispecdrp/simulations/ideal_spectrum_rv.py` |
