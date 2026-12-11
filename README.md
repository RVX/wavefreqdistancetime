# Wave Propagation Analyzer

A single-page tool for exploring how frequency, wavelength, period, and propagation speed relate across sound, materials, and radio frequencies. It includes synchronized calculations, visualizations, comparisons, and export tools.

![Wave analyzer showing the calculator, transducer and wave scope, and reference tables](./WAVE.png)

## Get started

Open [`wavefreqdistancetime.html`](./wavefreqdistancetime.html) in a modern browser. No installation, build step, or server is required. The calculator runs locally; an internet connection is needed to load its styling and fonts from CDNs.

1. Select a medium. Adjust air temperature, choose **SEAWATER** for ocean conditions, or edit the speed to use a custom medium.
2. Enter a frequency, wavelength, or period. The other values update automatically. Unit selectors convert the displayed number without changing the wave (for example, 1 Hz becomes 0.001 kHz).
3. Use the analysis tools below the calculator to compare media, inspect sampling, save a setup, or export results.

## Features

- **Wave calculator:** Edit frequency (Hz, kHz, MHz, GHz), wavelength (m, cm, mm, km), or period (s, ms, µs, ns, ps).
- **Media:** Choose air, vacuum/RF, fresh water, seawater, steel, oak, or a custom speed. Air speed responds to temperature.
- **Oceans and seas:** Choose one of nine regional seawater presets and adjust water temperature, salinity, and depth to estimate sound speed.
- **DSP reference:** Below the fractional wavelength matrix, see frequency-band classification, wavenumber, and sample counts at 44.1, 48, and 96 kHz.
- **Medium comparison:** Compare speed, wavelength, and period across selected media at the same frequency.
- **Wave scope:** Animate the wave and transducer phase; pause, reset, change visual speed, or scrub through 0°–360°.
- **Wavelength in context:** The scope labels the distance of one wavelength and automatically shows three nearby reference sizes, from a sand grain or person to a building or mountain range. Each card gives an illustrative dimension and the ratio **wavelength / reference dimension**. Icons and the wave drawing are not to physical scale; reference sizes are examples, not measurements of specific objects.
- **Sampling visualizer:** Choose a standard or custom sample rate (1 Hz–1 GHz), see sample points, and inspect the apparent alias frequency.
- **Save and share:** Save named presets in this browser, or copy a link that restores the current medium, values, units, phase, comparisons, and sample rate.
- **Copy and export:** Copy readings or a tab-separated report, and download the analysis as `wave-analysis.csv`.
- **Reference tables:** Expand **Reference tables: timing, wavelength & DSP** below the scope to see cycle timing, wavelength fractions, and DSP telemetry. The section is collapsed by default.

The scope speed affects only the illustration; it is not a real-time physical simulation and produces no sound. Saved presets stay in the current browser and are not synced. On phones, the page scrolls vertically and wide tables can scroll horizontally.

The centered header groups the logo, title, medium choices, and frequency presets. Temperature and phase use larger slider handles; the main workspace prioritizes the three numeric inputs beside the waveform, with reference details kept collapsed.

## Reference speeds

| Medium | Approximate speed |
| --- | ---: |
| Air at 20 °C | 343.2 m/s |
| Vacuum / RF | 299,792,458 m/s |
| Fresh water | 1,481 m/s |
| Seawater at 15 °C, salinity 35‰, surface | 1,506.7 m/s |
| Steel | 5,960 m/s |
| Oak | 3,850 m/s |

The material speeds are app reference values, not measurements of a specific environment or sample. The vacuum speed of light is exact (Bureau International des Poids et Mesures, n.d.).

Air speed is estimated as $v = 331.3\sqrt{1 + T_\mathrm{C}/273.15}$ m/s, where $T_\mathrm{C}$ is air temperature in °C. This is the ideal-gas square-root temperature relationship in Ling et al. (2016, Section 17.2, Equation 17.7), with the app using 331.3 m/s at 0 °C and 273.15 for the Celsius-to-kelvin offset.

### Ocean and sea conditions

Select **SEAWATER**, then a region. Edit **Water °C**, **Salinity (‰)**, or **Depth (m)** and leave the field to update the calculation. Each region keeps its own edited conditions for the current session; save a preset or copy a share link to preserve them. Comparison rows show each region's conditions, and reports/CSV include conditions for the active and compared water regions.

These are **illustrative starting scenarios**, not basin-wide averages, seasonal forecasts, or live measurements. All start at the surface (0 m):

| Region | Water temperature (°C) | Salinity (‰) |
| --- | ---: | ---: |
| Pacific Ocean | 15 | 34.5 |
| Atlantic Ocean | 15 | 35.5 |
| Indian Ocean | 25 | 35 |
| Arctic Ocean | -1 | 30 |
| Southern Ocean | 2 | 34 |
| Mediterranean Sea | 20 | 38 |
| Baltic Sea | 10 | 7 |
| Red Sea | 28 | 40 |
| Black Sea | 15 | 18 |

Sound speed uses a Coppens (1981) approximation, with temperature in tens of °C and depth in kilometers internally. The controls accept −2 to 35 °C, salinity 0–42 parts per thousand, and depth 0–4,000 m. These are input limits, not a guarantee of accuracy. Use physically plausible liquid-water conditions: the equation does not check freezing or model ice. Coppens excludes the Mediterranean Sea, Red Sea, and Persian Gulf from the simpler approximation; the app's Mediterranean and Red Sea presets are therefore illustrative estimates, not region-validated predictions.

**Implementation check.** At 30‰ salinity, the calculator matched three published computational examples to 0.01 m/s (*Sound speed in sea*, n.d.). This checks the implementation, not its accuracy against field measurements.

| Water temperature (°C) | Depth (m) | Published (m/s) | Calculator (m/s, rounded) |
| ---: | ---: | ---: | ---: |
| 0 | 10 | 1,442.55 | 1,442.55 |
| 20 | 1,000 | 1,532.46 | 1,532.46 |
| 10 | 2,000 | 1,516.96 | 1,516.96 |

Temperature, salinity, and depth usually increase sound speed when increased independently within typical seawater conditions; actual temperature and salinity also vary with depth. This tool estimates speed **at one point**, not a full sound-speed profile, ray path, or sonar travel time. Fresh water remains a separate fixed-speed reference.

## Relationships

The wave relations and sinusoidal phase model follow Ling et al. (2016, Sections 16.1–16.2).

| Quantity | Formula |
| --- | --- |
| Wavelength | $\lambda = v/f = vT$ |
| Frequency | $f = v/\lambda = 1/T$ |
| Period | $T = 1/f$ |
| Angular frequency | $\omega = 2\pi f$ |
| Wavenumber | $k = 2\pi/\lambda$ |

The core formula is **λ = v/f**: divide propagation speed (m/s) by frequency (Hz) to find the distance the wave travels in one cycle (m). In air at 20 °C, sound travels at about 343 m/s, so a 1 Hz wave has a wavelength of about 343 m; at 100 Hz, it is about 3.43 m. At a fixed speed, higher frequency means shorter wavelength.

**Phase and fractions.** A full cycle is $2\pi$ radians (360°). A phase fraction $p$ of one cycle corresponds to elapsed time $pT$ and distance $p\lambda$; for example, 90° is one quarter of a cycle.

**Sampling and aliasing.** At sample rate $F_s$, the calculator reports $F_s/f$ samples per cycle and a Nyquist frequency of $F_s/2$. For a single sinusoid, the apparent alias frequency is the distance from $f$ to the nearest integer multiple of $F_s$. For example, 30 kHz sampled at 44.1 kHz appears at 14.1 kHz (Smith, 1997, Chapter 3).

## Notes

- Medium speeds are approximate and vary with temperature, pressure, composition, material properties, and frequency.
- Nyquist indicators are educational comparisons, not anti-aliasing filters or a full signal analysis.
- The sampling display uses ideal point samples and may draw a reduced set of points at high sample densities.
- The animated scope illustrates wave shape and phase; it does not model attenuation, reflections, or a specific transducer.

## Publish with GitHub Pages

1. In the repository on GitHub, open **Settings → Pages**.
2. Choose **Deploy from a branch**, select `main` and `/(root)`, then save.
3. Once deployment finishes, visit [the analyzer page](https://rvx.github.io/wavefreqdistancetime/wavefreqdistancetime.html).

## References

Bureau International des Poids et Mesures. (n.d.). *SI base unit: Metre (m).* https://www.bipm.org/en/si-base-units/metre

Coppens, A. B. (1981). Simple equations for the speed of sound in Neptunian waters. *The Journal of the Acoustical Society of America, 69*(3), 862–863. https://doi.org/10.1121/1.385486

Ling, S. J., Sanny, J., & Moebs, W. (2016). *University physics volume 1*. OpenStax. https://openstax.org/details/books/university-physics-volume-1

Smith, S. W. (1997). *The scientist and engineer's guide to digital signal processing*. California Technical Publishing. https://www.dspguide.com/pdfbook.htm

*Sound speed in sea. Coppens equation*. (n.d.). SonarDocs. https://gorbatschow.github.io/SonarDocs/sound_speed_sea_coppens.en/

## Authorship and license

Created by **Victor Mazon Gardoqui**. Copyright © 2010–2026 Victor Mazon Gardoqui.

This project is released under the [MIT License](./LICENSE).
