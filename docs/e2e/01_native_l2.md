# Native L2

Inject a radial velocity into the BT-Settl lte040 template, paint the shifted
spectrum onto the native BSPEC L2 wavelength grid, and recover it with
`StellarRVPrimitive`. This path does not build a detector image.

Two line lists are recovered from the same spectrum.

1. The original list is the packaged depth-weighted delta mask
   (`lte040.0-4.5-0.0a+0.0.BT-Settl.spec.7.delta.mas`, 6857 lines).
2. The ccfopt list is built on this path's RV = 0 spectrum from that same
   seed. Each kept line is shifted by its own measured RV,
   \(\lambda' = \lambda(1 + \mathrm{RV}/c)\), and iterated until that line's
   CCF is at 0. The lines stay deltas. 725 lines are kept.

## Setup

The template is BT-Settl `lte040.0-4.5-0.0a+0.0.BT-Settl.spec.7` (4000 K).
The spectrograph is BSPEC, orders 110-148, fiber 1. `build_l2` Doppler-shifts
the template and paints it onto the detector wavelength grid with
`n_fine=512`.

`StellarRVPrimitive` returns the fiber-average RV. The arguments are the
[overview](../00_overview.md) defaults.

Injected RV runs from -20 km/s to +20 km/s in steps of 1 km/s (41 trials).

## Recovery

$\mu$ is the mean, over the inject grid, of the fiber-average RV minus
the injected RV. $\sigma$ is the standard deviation of $\Delta$, where
$\Delta$ subtracts the value at 0 km/s. Both are in cm/s. $\sigma$ is the
same number as the standard deviation of the bias.

| Line list | $\mu$ (cm/s) | $\sigma$ (cm/s) |
|-----------|-----------------:|--------------------:|
| Original | 85.90 | 20.08 |
| ccfopt | 4.00 | 4.93 |

At inject = 0 the ccfopt fiber average is 0.00 cm/s, because each line was
zeroed on that spectrum. The 4.93 cm/s scatter is the change in that average
as the lines move across pixels.

![Native L2 residual for both line lists](../../assets/plots/e2e_native_l2_rv.png)

## Code

| Piece | Location in `HISPEC_DRP` |
|-------|--------------------------|
| Both line lists on one L2 | `hispecdrp/simulations/e2e_line_list_rv.py` |
| Paint | `hispecdrp/simulations/spectra.py` (`build_l2`) |
| `StellarRVPrimitive` call | `hispecdrp/simulations/spectra.py` (`recover_stellar_rv`) |
