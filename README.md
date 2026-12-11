# Wave Propagation Analyzer

A single-page tool for exploring how frequency, wavelength, period, and propagation speed relate across sound, materials, and radio frequencies. It includes synchronized calculations, visualizations, comparisons, and export tools.

![Wave analyzer showing the calculator, transducer and wave scope, and reference tables](./WAVE.png)

## Get started

Open [`wavefreqdistancetime.html`](./wavefreqdistancetime.html) in a modern browser. No installation, build step, or server is required. The calculator runs locally; an internet connection is needed to load its styling and fonts from CDNs.

1. Select a medium. Adjust the temperature for air, or edit the speed to use a custom medium.
2. Enter a frequency, wavelength, or period and choose its unit. The other values update automatically.
3. Use the analysis tools below the calculator to compare media, inspect sampling, save a setup, or export results.

## Features

- **Wave calculator:** Edit frequency (Hz, kHz, MHz, GHz), wavelength (m, cm, mm, km), or period (s, ms, µs, ns, ps).
- **Media:** Choose air, vacuum/RF, fresh water, seawater, steel, oak, or a custom speed. Air speed responds to temperature.
- **DSP reference:** View frequency-band classification, wavenumber, and sample counts against 44.1, 48, and 96 kHz sample rates.
- **Medium comparison:** Compare speed, wavelength, and period across selected media at the same frequency.
- **Wave scope:** Animate the wave and transducer phase; pause, reset, change visual speed, or scrub through 0°–360°.
- **Sampling visualizer:** Choose a standard or custom sample rate (1 Hz–1 GHz), see sample points, and inspect the apparent alias frequency.
- **Save and share:** Save named presets in this browser, or copy a link that restores the current medium, values, units, phase, comparisons, and sample rate.
- **Copy and export:** Copy readings or a tab-separated report, and download the analysis as `wave-analysis.csv`.
- **Reference tables:** Review cycle timing and fractional wavelengths, with copy controls.

The scope speed affects only the illustration; it is not a real-time physical simulation and produces no sound. Saved presets stay in the current browser and are not synced. On phones, the page scrolls vertically and wide tables can scroll horizontally.

## Reference speeds

| Medium | Approximate speed |
| --- | ---: |
| Air at 20 °C | 343.2 m/s |
| Vacuum / RF | 299,792,458 m/s |
| Fresh water | 1,481 m/s |
| Seawater | 1,500 m/s |
| Steel | 5,960 m/s |
| Oak | 3,850 m/s |

These are reference values, not measurements of a specific environment or sample. Air speed is estimated with \(v = 331.3\sqrt{1 + T/273.15}\), where \(T\) is temperature in °C.

## Relationships

| Quantity | Formula |
| --- | --- |
| Wavelength | \(\lambda = v/f\) |
| Frequency | \(f = v/\lambda\) |
| Period | \(T = 1/f\) |
| Angular frequency | \(\omega = 2\pi f\) |
| Wavenumber | \(k = 2\pi/\lambda\) |

The core formula is **\(\lambda = v/f\)**: divide the wave's speed by its frequency to find the distance it travels during one cycle. Here, \(v\) is speed in meters per second, \(f\) is frequency in cycles per second (hertz), and \(\lambda\) is wavelength in meters. For example, sound travels through air at about 343 m/s at 20 °C, so a 1 Hz wave has a wavelength of about 343 m; at 100 Hz, its wavelength is about 3.43 m. At a fixed speed, higher frequency means shorter wavelength.

The period \(T\) is the time for one cycle, so \(T = 1/f\). The other formulas describe the same relationships in terms of frequency, angular frequency, and wavenumber.

## Notes

- Medium speeds are approximate and vary with temperature, pressure, composition, material properties, and frequency.
- Nyquist indicators are educational comparisons, not anti-aliasing filters or a full signal analysis.
- The sampling display uses ideal point samples and may draw a reduced set of points at high sample densities.
- The animated scope illustrates wave shape and phase; it does not model attenuation, reflections, or a specific transducer.

## Publish with GitHub Pages

1. In the repository on GitHub, open **Settings → Pages**.
2. Choose **Deploy from a branch**, select `main` and `/(root)`, then save.
3. Once deployment finishes, visit [the analyzer page](https://rvx.github.io/wavefreqdistancetime/wavefreqdistancetime.html).

## Authorship and license

Created by **Victor Mazon Gardoqui**. Copyright © 2010–2026 Victor Mazon Gardoqui.

This project is released under the [MIT License](./LICENSE).
