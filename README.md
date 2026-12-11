# Wave Frequency, Distance & Time

A browser-based wave propagation and transducer analyzer. Explore how frequency, wavelength, period, and propagation speed relate across sound, materials, and radio frequencies—with synchronized calculations, an animated wave scope, and practical reference tables.

![Wave analyzer showing the calculator, transducer and wave scope, and timing and wavelength tables](./WAVE.png)

*Example: a 0.5 Hz wave in air at 20 °C has a period of 2 seconds and a wavelength of about 686.43 m.*

## Open the instrument

Open [`wavefreqdistancetime.html`](./wavefreqdistancetime.html) in a modern browser. There is no build step, installation, or server required.

The page loads Tailwind CSS and fonts from CDNs, so an internet connection is needed for the intended styling and typography. The calculator itself runs in your browser and does not need a backend.

## Using the calculator

### Choose the propagation medium

Select a preset in the top bar:

| Medium | Reference speed |
| --- | ---: |
| Air | Temperature-dependent; approximately 343.2 m/s at 20 °C |
| Vacuum / RF | 299,792,458 m/s (speed of light) |
| Fresh water | 1,481 m/s |
| Seawater | 1,500 m/s |
| Steel | 5,960 m/s |
| Oak | 3,850 m/s |
| Custom | Enter a propagation speed in m/s |

These are reference values, not measurements of a specific sample or environment. For air, adjust the temperature control to update the estimated speed of sound. You can also edit the speed directly; doing so switches the medium to **Custom**.

### Enter a wave value

Edit any one of the three main inputs:

- **Frequency (f):** Hz, kHz, MHz, or GHz.
- **Wavelength (λ):** m, cm, mm, or km.
- **Period (T):** seconds, milliseconds, microseconds, nanoseconds, or picoseconds.

The other two values update automatically using the selected medium's speed. Use the quick frequency buttons for common audio frequencies and 2.4 GHz.

### Explore the readouts

- **Spectrum and DSP telemetry:** frequency-band classification, wavenumber, samples per cycle, and a Nyquist comparison for 44.1, 48, and 96 kHz sample rates.
- **Medium comparison:** compare speed, wavelength, and period across selected propagation media at the current frequency.
- **Sampling and aliasing visualizer:** compare a continuous sinusoid with ideal sample points, choose a standard or custom sample rate, and inspect its folded alias frequency.
- **Transducer excursion timing:** full-cycle, half-cycle, quarter-cycle, and eighth-cycle durations, with copy buttons.
- **Fractional wavelength matrix:** distances for λ, λ/2, λ/4, λ/5, λ/8, and λ/10 in metric and imperial units.
- **Wave scope:** an animated speaker-cone illustration and a traveling-wave plot showing one wavelength and one period. Pause, reset the phase, adjust the visualization speed, or scrub from 0° to 360°.
- **Save, share, and export:** save named presets in this browser, copy a URL containing the current setup, copy a report, or download a CSV.
- **Copy buttons:** copy displayed values for use in other applications.

The scope's speed setting controls the *visual animation*, not the physical propagation speed or audible playback. **AUTO-SYNC** adjusts the animation rate for visibility; it is not a real-time simulation at every frequency.

Saved presets use this browser's local storage and are not synced between devices. The share link includes the frequency, medium, units, comparison selection, sample rate, and phase. If you open the app as a local file, the link points to its GitHub Pages address; publish the latest version first for recipients to see the same features and settings.

## Relationships used

For a periodic wave traveling at speed \(v\):

| Quantity | Relationship | Meaning |
| --- | --- | --- |
| Wavelength | \(\lambda = v/f\) | Distance covered in one cycle |
| Frequency | \(f = v/\lambda\) | Cycles per second |
| Period | \(T = 1/f\) | Time for one cycle |
| Angular frequency | \(\omega = 2\pi f\) | Phase change per second, in rad/s |
| Wavenumber | \(k = 2\pi/\lambda\) | Phase change per meter, in rad/m |

For example, at 1 Hz in air at 20 °C (about 343.2 m/s), the period is 1 second and the wavelength is about 343.2 meters.

## Notes and limitations

- Medium speeds are approximate reference values. Real propagation speed can vary with temperature, pressure, composition, material properties, and frequency.
- The air estimate uses \(v = 331.3\sqrt{1 + T/273.15}\), with temperature \(T\) in °C.
- The Nyquist readout compares the entered frequency with half of each listed sample rate. It is an educational reference, not a complete analysis of a sampled signal or an anti-aliasing filter.
- The sampling visualizer uses ideal point samples. For readability it draws at most about 180 sample points across its display window when the selected rate would produce more; high sample density is therefore visually decimated.
- The animated scope illustrates phase and wave shape; it does not produce sound or model attenuation, reflections, or a particular real-world transducer.
- Clipboard access can depend on browser support and permissions.

## Run locally

No dependencies or build tools are required. Open `wavefreqdistancetime.html` directly in a modern browser. Alternatively, serve the folder with any static web server. The page now scrolls vertically on smaller screens and on desktop when the added analysis tools extend beyond the viewport.

## Publish with GitHub Pages

To host the page from this repository:

1. Open the repository's **Settings → Pages** on GitHub.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and the `/(root)` folder, then save.
4. After GitHub Pages finishes deploying, open:
   `https://rvx.github.io/wavefreqdistancetime/wavefreqdistancetime.html`

The repository root does not currently have an `index.html`, so use the full page URL above unless you add an index page.

## Project files

- `wavefreqdistancetime.html` — the complete single-file application (HTML, CSS, and JavaScript).
- `README.md` — project overview and usage guide.

## Authorship and license

Created by **Victor Mazon Gardoqui**. Copyright (c) 2010-2026 Victor Mazon Gardoqui.

Unless otherwise noted, this project is released under the [Creative Commons
Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0)](./LICENSE).
When sharing or adapting it, credit the author, link to the license, indicate
changes, and share adaptations under the same license.

CC BY-SA is designed for creative works rather than software. This project uses
it in accordance with the author's preference; software projects seeking a
software-specific license may prefer a license such as GPL-3.0-or-later.
