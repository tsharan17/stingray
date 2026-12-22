<div align="center">

<img src="images/fork-banner.svg" alt="Stingray (personal fork)" width="100%">

# Stingray (personal fork)

## ***"A workspace for contributing to X-ray timing"***

**This is T Sharan's fork of [StingraySoftware/stingray](https://github.com/StingraySoftware/stingray).**<br>
Stingray is a Python library for spectral timing of astrophysical X-ray data. All credit for it belongs to its authors.

![fork of: StingraySoftware/stingray](https://img.shields.io/badge/fork%20of-StingraySoftware%2Fstingray-1f6feb?logo=github&logoColor=white)
![language: Python](https://img.shields.io/badge/language-Python-3776ab?logo=python&logoColor=white)
![license: MIT](https://img.shields.io/badge/license-MIT-blue)

<table>
  <tr>
    <td align="center" width="33%"><h3>⭐ Use Stingray</h3><sub>Go to the <a href="https://github.com/StingraySoftware/stingray">original project</a></sub></td>
    <td align="center" width="33%"><h3>📖 Learn it</h3><sub>Read the <a href="https://docs.stingray.science">documentation</a></sub></td>
    <td align="center" width="33%"><h3>🌿 See my work</h3><sub>Three branches, listed below</sub></td>
  </tr>
</table>

</div>

---

## Contents

[What Stingray does](#what-stingray-does) · [Work in this fork](#work-in-this-fork) · [Install the real thing](#install-the-real-thing) · [Citing and licence](#citing-and-licence)

## What Stingray does

- Time series methods: power spectra, cross spectra, covariance spectra, lags and more
- Loading FITS event files from different missions
- Simulating light curves and event lists with different kinds of variability

The original README is kept unchanged in **[README.rst](../README.rst)**.

## Work in this fork

| Branch | What it is | Upstream issue |
|---|---|---|
| [`feat-pulsar-periodogram`](https://github.com/tsharan17/stingray/tree/feat-pulsar-periodogram) | Adds a `PulsarPeriodogram` class | [#243](https://github.com/StingraySoftware/stingray/issues/243) |
| [`fix-truncate-metadata`](https://github.com/tsharan17/stingray/tree/fix-truncate-metadata) | Fixes the `tstart` and `tseg` calculation in `truncate`, and handles empty arrays | [#910](https://github.com/StingraySoftware/stingray/issues/910) |
| [`test-phase-lag`](https://github.com/tsharan17/stingray/tree/test-phase-lag) | Unit test for the phase lag logic | [#358](https://github.com/StingraySoftware/stingray/issues/358) |

These are the author's branches. Being here does not mean they were merged upstream.

## Install the real thing

```bash
pip install stingray
```

## Citing and licence

If you use Stingray in research, follow the citation guidance in the [original project](https://github.com/StingraySoftware/stingray). It is released under the
[MIT licence](../LICENSE.rst).
