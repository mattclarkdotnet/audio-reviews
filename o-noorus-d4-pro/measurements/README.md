# D4 Pro measurement downloads

The [53 selected REW measurements](https://github.com/mattclarkdotnet/audio-reviews/releases/download/d4-pro-v1/D4-Pro-REW-selected.zip) are the easiest place to start. Open individual `.mdat` files in Room EQ Wizard to compare inputs, loads and control settings. [Collection guide](selected/) · [Measurement index with conditions and results](selected/INDEX.csv)

## Sustained power

Both channels drove separate nominal 4 Ω loads. The ADC captured the left speaker output at 96 kHz. The capture WAVs include lead-in and stop timing; the times in the review are the loaded test intervals. The 20 W run completed its programmed hour. The reviewer stopped the 40 W run after about 53 minutes.

| Test | ADC recording |
| --- | --- |
| 19.9 W average, 12.5 dB crest factor | [20 W WAV, 1.38 GB](https://github.com/mattclarkdotnet/audio-reviews/releases/download/d4-pro-v1/D4-Pro-thermal-20W.wav) |
| 39.8 W average, 6.5 dB crest factor | [40 W WAV, 1.22 GB](https://github.com/mattclarkdotnet/audio-reviews/releases/download/d4-pro-v1/D4-Pro-thermal-40W.wav) |

The WAVs contain mono floating-point ADC samples. Each run’s `capture-result.json` gives the voltage conversion in `volts_per_pcm_sample`. Its `thermal-summary.json` records the waveform SHA-256, measured power, peak voltage and run duration. The 40 W record also describes the heated steel support.

## Sources for the article

[Download the article source data, 65 MB](https://github.com/mattclarkdotnet/audio-reviews/releases/download/d4-pro-v1/D4-Pro-article-sources.zip). The [source index](source-index.csv) lists the topic, path, size and checksum for each file. The six native REW figures also have a [figure-to-measurement index](native-figures.csv) giving the exact trace and whole-session file.

| Article section | Where to look |
| --- | --- |
| Seven-input comparison, RCA noise and 10 W reference | Folders 01–07 of the selected ZIP contain the individual dashboards and available noise measurements. The source ZIP adds the repeat measurements behind the quoted ranges, the analogue gain tables and the headroom checks on RCA and balanced. |
| USB sample-rate investigation | Four USB comparison sessions contain 200 Hz and 1 kHz measurements, including the native 48 kHz source and the return to 48 kHz with the charger connected. In the native 48 kHz run the saved traces passed configuration checks before an optional repeat was stopped. Folder 06 of the selected ZIP distinguishes measurements before and after the update procedure. |
| Frequency response, multitone and IMD | Folders 01–04, 06–07 and 10 contain the input and load sweeps. Folder 01 contains the complex signals. The source ZIP includes the response data behind the overlay and the repeated multitone result. |
| Short-term power | Folder 11 contains the five REW stepped measurements and their per-step CSVs. Use the CSVs for the numerical curves. The source ZIP includes the original callback series and the accepted point indices. The final bench-supply step tripped protection and is flagged in the data. |
| Sustained power and noise from the enclosure | The two WAVs are listed above. The source ZIP adds the temperature readings, telemetry, waveform checks, and the phone and bench observations. The electrical recordings were taken at the speaker terminals. |
| Speaker, sub and tone controls | Folders 08 and 09 contain the native sweeps. The source ZIP includes the six aligned crossover traces used in the published figure, the 100 ms subwoofer impulse-window analysis and the matched tone/bypass noise measurements. |
| Operating behaviour | The source ZIP includes the idle-power and volume-memory records, the coaxial and optical returns following input reselection, and the 5 W right-channel captures before and after recovery. The elevated third harmonic belongs to the observed temporary state. |

The measurements use REW 5.40 Beta 135. Source files retain their bench filenames so UUIDs and run records can be matched across the downloads. The early optical runs with superseded ADC settings, failed setup checks and routine save backups are outside this collection.

[SHA-256 checksums for all four downloads](SHA256SUMS) · [Review](../)
