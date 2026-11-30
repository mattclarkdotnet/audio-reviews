# O-NOORUS D4 Pro — selected REW measurements

Representative data accompanying the ASR review. Open the `.mdat` files in REW; each contains one measurement. Select several files to compare traces. `INDEX.csv` lists input, controls, load, source level and numerical results; `MANIFEST.json` adds original project-relative source paths, UUIDs and checksums.

## Start here

- **01-RCA:** 1/5/10 W dashboards, output noise, frequency response, multitone, SMPTE and 19/20 kHz IMD.
- **02–05:** balanced, optical, coaxial and HDMI ARC comparisons.
- **06-USB:** 44.1/48 kHz dashboards before and after the firmware-update procedure, plus the original response sweeps.
- **07-Bluetooth:** SBC dashboard and response.
- **08-Crossover:** speaker HPF and subwoofer LPF at bypass/60/80/120 Hz.
- **09-Tone:** all six endpoints, centre references, and matched centred/bypass dashboards.
- **10-Load-and-channel:** right-output 4/8 Ω response comparison and clean right-channel 5 W return.
- **11-Power:** supplied-adapter and bench-supply stepped tests, with authoritative per-step CSV values and the plotted comparison.

Normal speaker tests drive both channels into separate 4 Ω loads while capturing one output. The ADC operates at 96 kHz with a 20 Hz–20 kHz distortion/noise analysis band. See INDEX for exceptions, including the R-only 8 Ω check and line-level subwoofer capture. Noise traces have the source stopped. Sample-rate fields distinguish the source transport from the ADC.

## Comparing response curves

Native response files retain their IR with 1000 ms Hann windows on each side and no smoothing. For input/load overlays, align the curves at 1 kHz. To reproduce `08-Crossover/measured-branches.png`, set the left Hann window to 100 ms on all four sub measurements, including bypass, and keep the right window at 1000 ms. Use the saved windows on the speaker measurements. Divide each filtered response by its own bypass reference and align the passbands using the 80 Hz pair. The two paths were measured at different signal levels, so the overlay compares filter shapes. Tone endpoints use `Tone_centre_initial_reference`; verified later centre and bypass returns are included separately.

## Power data

The `.mdat` files are the original native stepped measurements. This REW beta repeated some results in saved stepped-measurement exports; use the accompanying `_per_step.csv` values for numerical power/distortion analysis. Those CSVs come from the live per-step callbacks used for the review graph, retain acquisition order and identify excluded points. The final bench-supply step caused shutdown and is marked excluded. Both channels were driven, L was measured, and thermal paste had been renewed. The bench supply was 48 V with a 15 A current limit; the supplied adapter was 48 V/5 A.

## Selection and integrity

Setup probes, repeated backups, superseded early optical settings and troubleshooting sweeps are omitted. Distinct before/after firmware captures and useful return checks are retained. Copies of a capture are deduplicated by measurement UUID and SHA-256; each selected file was opened in REW and checked against its recorded UUID. Original whole-condition sessions remain intact in the project archive.

| Folder | REW files |
| --- | ---: |
| 01-RCA | 8 |
| 02-Balanced | 3 |
| 03-Optical | 3 |
| 04-Coaxial | 3 |
| 05-HDMI-ARC | 1 |
| 06-USB | 6 |
| 07-Bluetooth | 2 |
| 08-Crossover | 8 |
| 09-Tone | 11 |
| 10-Load-and-channel | 3 |
| 11-Power | 5 |

Recorded with REW 5.40 Beta 135. File checksums are in `SHA256SUMS`.
