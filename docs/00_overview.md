# Overview

## Purpose

Document HISPEC ideal-spectrum RV recovery experiments. The basic pages paint
a spectrum onto a wavelength grid and stop there. The end-to-end pages take
the same kind of injection through the reduction.

## Basic tests

These are limited tests. There is no detector image and no calibration
pipeline.

| Test | Relevant code |
|------|----------------|
| Single Gaussian line | `hispecdrp/simulations/gaussian_line_rv.py` |
| Single template line | `hispecdrp/simulations/template_line_rv.py` |
| Several lines on one order | `hispecdrp/simulations/template_order_lines_rv.py` |

## End-to-end tests

One BT-Settl spectrum is Doppler-shifted, then recovered on three paths.
Each path adds the next stage of the reduction and ends in `StellarRVPrimitive`.

Each path is run twice on the same spectrum: once with the packaged
depth-weighted delta line list, and once with a ccfopt line list. The
native L2 path uses the ccfopt list built on the native L2 spectrum at
inject = 0. The rate-map and UTR paths each use a separate ccfopt list
rezeroed on that path's own spectrum at inject = 0.

| Test | What runs | Relevant code |
|------|-----------|----------------|
| Native L2 | Paint onto the L2 wavelength grid, then `StellarRVPrimitive` | `e2e_line_list_rv.py` |
| Rate map | Native rate map, LFC wavelength solution, unity fiber flat, flux calibrated to the native L2, then `StellarRVPrimitive` | `e2e_line_list_rv.py` |
| UTR | Closed noiseless ramp, pixel calibrations through Stages 0-2, same LFC solution, extracted blackbody fiber flat, then `StellarRVPrimitive` | `e2e_line_list_rv.py` |

The runner is `hispecdrp/simulations/e2e_line_list_rv.py`. These pages use
the defaults below.

[L0 and L1](e2e/04_l0_l1.md) is a separate test. It paints a PHOENIX spectrum
through a rate map and through a direct L1 spectrum, then recovers each one
with the intrinsic line mask and with the RV-bias-corrected mask.

## Defaults

Unless a page says otherwise:

- Template: BT-Settl `lte040.0-4.5-0.0a+0.0.BT-Settl.spec.7`
- Spectrograph: BSPEC, orders 110-148
- Fiber: 1
- Paint oversampling: `n_fine=512`
- Inject grid: -20 km/s to +20 km/s in steps of 1 km/s

## StellarRV arguments

Every end-to-end recovery calls `StellarRVPrimitive` with `ccf_line_mask`.
The search grid is centered on the injected RV. The centroid is the
line-mask Gaussian fit. Resampling stays on, so a finite-width mask line is
legal. Every finite line is kept.

| Argument | Value |
|----------|------:|
| `v_step_coarse` | 10 m/s |
| `v_half_window` | 20000 m/s |
| `mask_ccf_pixel_interp_order` | 3 (Lanczos-3) |
| `mask_ccf_resample` | true |
| `window_line_by_line` | true |
| `window_size_um` | $5.65\times 10^{-5}$ um |
| `outlier_sigma` | $10^{30}$ |
| `ccf_input_velocity` | injected RV |

## ccfopt line list

The seed is the packaged depth-weighted delta list. Each seed line is
matched to its own CCF on the native L2 spectrum at inject = 0 and shifted
by that line's RV,

$$\lambda' = \lambda \left(1 + \frac{\mathrm{RV}}{c}\right)$$

The shift is repeated until the line's CCF is at 0. Lines that do not reach
that zero are dropped. The kept lines stay deltas. The native L2 path reads
this file. The rate-map path reads a second file built the same way on its
flux-calibrated spectrum at inject = 0. The UTR path reads a third file
built the same way on its Stage 0-2 spectrum at inject = 0.

## Metric definitions

For line $i$ at injected bulk velocity $v$:

$$\mathrm{bias}_{i}(v) = \mathrm{RV}_{i}(v) - v,\qquad \Delta_{i}(v) = \mathrm{bias}_{i}(v) - \mathrm{bias}_{i}(0)$$

Aggregate line scatter and mean-RV statistical scale:

$$\mathrm{RMS} = \sqrt{\langle \Delta^2 \rangle},\qquad \frac{\mathrm{RMS}}{\sqrt{N}}$$

where $N$ is the number of lines common (finite) across the inject grid.
On the end-to-end pages the reported RV is the fiber average, so $N$ is one
per trial and the bias is that average minus the injected velocity. $\mu$ is
the mean of that bias over the inject grid, in cm/s. $\sigma$ is the
standard deviation of $\Delta$, in cm/s.
