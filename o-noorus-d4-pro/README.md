# O-NOORUS D4 Pro review

Matt Clark (mcdn) · [Published on Audio Science Review, 29 November 2026](https://www.audiosciencereview.com/forum/index.php?posts/2730349/) · [Measurements and downloads](measurements/)

This is a review and measurements of the O-NOORUS D4 Pro. It was sent to me by the company and following my usual policy with review items it will be donated to a local charity. It costs US$169 from the O-NOORUS shop.

Overall it's a well designed product with an excellent power stage - especially for the price - but the USB input has a problem you'll see later in the review. There was a lot to test, so if there's something people really want to know ask in the comments and I'll see what I can do.

Four quokkas out of five so long as you don't need USB input. It's rare to find a proper sub out implementation, flat frequency response and such good power output at this price range, especially with so many input options.

![four quokkas](review-assets/four-quokkas.png)

It's a compact unit with a lot of connections

![front](review-assets/front.jpg)

*Front panel photo from O-NOORUS*

![rear](review-assets/rear.jpg)

*Rear panel photo from O-NOORUS*

## Features

The feature list is extensive:

- Adjustable high pass and low pass filters
- Bass/Mid/Treble tone controls
- HDMI ARC
- USB in
- RCA and TRS in
- Bluetooth in
- Coax and Toslink SPDIF in
- Subwoofer output

Changes from the D4 include a balanced analogue input alongside RCA, and on the front you get separate filters for the speakers and sub as well as bass, mid and treble controls. I tried all seven inputs, measured what the knobs actually do, and ran each channels into its own 4ohm dummy load to see how the long term power stands up.

## Build quality

It's a well put together enclosure with some venting for airflow. When we take the lid off we can see broad adherence to the TPA3255 reference design, with film caps at the output, decently sized inductors, and bulk capacitors that are more than the minimum requirement. The manual calls the arrangement PBTL, but it's BTL with one TPA3255 doing standard stereo duty. The TPA3255 is mounted on the underside of the board and contacts the case through thermal grease, making the case the heatsink. [Manufacturer’s specifications](https://www.o-noorus.com/products/o-noorus-d4-pro-tpa3255-pffb-stereo-hpf-lpf-amplifier-with-balance-hdmi-arc-bluetooth-usb-optical-coaxial-rca-input-3-band-stereo-eq-tone-and-bypass)

![board](review-assets/board.jpg)

## Measurements

I used REW 5.4, a 25kHz AES17 filter and a Cosmos ADC running at 96 kHz. An SMSL SU-1 provided SE signals, and a Topping D10 Balanced provided differential signals, coax and toslink. ARC came from an LG TV, and BT from a Mac laptop. By default both channels were driven into their own 4 Ω dummy loads and I measured the left output, with the tone controls and filters in bypass. Distortion and noise figures cover 20 Hz to 20 kHz.

### How do the inputs compare?

First the usual 1 kHz dashboard, 5 W into 4 Ω, with an SMSL SU-1 feeding RCA. I got **88.4 dB SINAD**, a little shy of the 90 dB spec but very respectable.

![rca dashboard](review-assets/rca-dashboard.png)

It's the 113 µV of A-weighted noise that sets the SNR, while THD was about 0.0013% against a spec of 0.004%. That noise is on the high side for a TPA3255, so the 106dB manufacturer claimed SNR is met but at 120W output.

Here’s how the seven inputs did at the same 5 W output. The volume numbers are what the D4 displayed.

| Input | Volume | 1 kHz SINAD |
| --- | --- | --- |
| RCA | 64 | 88.4 dB |
| Balanced analogue | 64 | 88.3 dB |
| Coaxial | 42 | 86.6 dB |
| Optical | 42 | 86.1–86.3 dB |
| HDMI ARC | 42 | 85.7–85.8 dB |
| USB, 44.1kHz | 76 | 68.8 dB |
| USB, 48kHz | 76 | 67.0 dB |
| Bluetooth, SBC at 44.1 kHz | 76 | 66.7 dB |

Optical, coax and ARC are all within 3 dB of RCA. That’s quite a change from the old D4. For the ARC measurement I ran 48 kHz/16-bit stereo PCM from a PC into an LG TV and selected PCM on the way out to the amp. I was unable to get the amp to negotiate an eARC connection with my LG TV.

![arc dashboard](review-assets/arc-dashboard.png)

The analogue inputs are pretty much tied at 1 kHz. I could feed them 1.85 V RMS on RCA and 3.75 V RMS on balanced without seeing any gain compression. At volume 64 I measured 19.1 dB of gain on RCA, rising to about 30 dB at maximum volume, as specified.

For those interested in the TPA3255 itself, TI got about 93.5 dB SINAD at 10 W on its PFFB reference board. I got 89.4 dB through the Pro’s RCA input at 10 W. TI used a 51 V supply and 15.9 dB of gain, against 48 V and 19.1 dB here. The difference in output noise is a little more evident, 46 µV A-weighted on the reference board against 113 µV on the complete amp. [TI PFFB measurements, Tables 47–48](https://www.ti.com/lit/an/slaa788a/slaa788a.pdf#page=43)

### What’s going on with USB?

There’s something odd in the USB spectrum. On 48 kHz playback I put in a 1 kHz tone and got extra peaks at 2.9 and 4.9 kHz. When I dropped the tone to 200 Hz they moved to 3.7 and 4.1 kHz. Both pairs sit either side of 3.9 kHz, and 48 minus 44.1 happens to be 3.9. That gave me something to try.

I tried generating the tone directly at 48 kHz, leaving REW to measure at 96 kHz. Same peaks. Changing USB playback to 44.1 kHz knocked them down considerably. Back to 48 kHz and up they came again. That made me suspicious of the sample-rate conversion somewhere along the USB path.

O-NOORUS have since told me the issue is caused by the shared Bluetooth/USB codec, which is basically knocking the USB performance down to bluetooth levels, and that they plan to fix this in the next hardware revision.

Bluetooth gave a similarly poor headline number, although its extra peaks were in different places. This was SBC at 44.1 kHz. Given how much better the same amp does over optical, I’d use an external DAC into RCA or a USB-to-S/PDIF converter if my source were a computer.

![usb 44100](review-assets/usb-44100.png)

![usb 48000](review-assets/usb-48000.png)

### Frequency response

USB also loses quite a bit at the top end. In the upper panel below, look where the USB curves reach 20 kHz. I got −7.5 dB at the 44.1 kHz playback rate and −4.1 dB at 48 kHz. Bluetooth was 7 dB down. The rest of the inputs have excellently flat responses.

![frequency response](review-assets/frequency-response.png)

Optical and coax sit almost on top of one another. RCA stayed within −0.16 to +0.07 dB across the audio band. Balanced is the interesting one at the other end of the graph. It’s only 0.34 dB down at 100 Hz but 3.2 dB down at 20 Hz. If you want full bass extension from an external DAC, I’d use the RCA sockets.

The lower panel is a different comparison, both curves from the right speaker output on RCA and referenced to 1 kHz. At 4 Ω both channels were driven. For the 8 Ω spot check I drove the right channel alone and left the other one unloaded. The curves differ in shape by at most 0.55 dB, nearly all of it at the top end. At 20 kHz the 8 Ω response is up just 0.43 dB. Keeping that end of the response reasonably flat as the load changes is one reason to take the feedback from the speaker side of the output filter. The Pro does pretty well here.

### Multitone

Here’s the RCA input at 5W total power. Distortion and noise came to 0.024%.

![rca multitone](review-assets/rca-multitone.png)

The 60 Hz/7 kHz SMPTE pair gave 0.014% IMD. Move both tones up to 19 and 20 kHz and it gets a bit messier, at 0.091%. Most of the extra products are up around the two tones. The 1 kHz difference tone you might be looking for over on the left is quite a bit lower.

![rca 19 20khz](review-assets/rca-19-20khz.png)

### Short term power

The supplied brick is rated at 48 V/5 A. The figure O-NOORUS gave for this review was 205 W × 2 into 4 Ω at 10% THD+N, so both the distortion figure and how long you ask for that much power are going to matter.

![power](review-assets/power.png)

These are short 1 kHz steps with a rest between them, both channels driven, left measured. With the supplied brick the 1% knee is at about **170 W**. Follow that curve a little further and something interesting happens. By 10% THD+N the fundamental is back down around 167 W. Turning it up bought plenty more distortion, just no more useful output.

I kept the voltage at 48 V and set my bench supply’s current limit to 15 A. That took the 1% figure to about **195 W**. I got 227 W at 8.75% THD+N, then the amp shut down on the next step. So the quoted power is plausible with a bigger supply, though going from 170 to 195 W gets you all of 0.6 dB more headroom at 1%. I’d keep the supplied brick. For comparison TI quote 255 W/channel at 1% into 4 Ω for the chip with a 51 V supply. [TPA3255 datasheet](https://www.ti.com/lit/ds/symlink/tpa3255.pdf)

### Long term power

For the longer runs I went back to the supplied brick and used periodic pink noise on both channels. The 20 W run actually had the higher peaks. I reduced the crest factor for the second run so I could put more heat into the amp without running out of peak voltage first.

| Average output measured on L | Peak above RMS | Run time | Latest case reading under load |
| --- | --- | --- | --- |
| 19.9 W | 12.5 dB | 60 min | 48 °C |
| 39.8 W | 6.5 dB | 53 min | 58 °C |

Air temperature was 22 °C. During the 40 W run the amp was sitting on the steel plate carrying the dummy-load heatsinks, and the plate itself got to 39 °C. I stopped it after 53 minutes, still delivering essentially the same output as in the first minute. Neither run had a dropout. That’s a decent showing for a little passively cooled amp. Obviously you'll get more heating in a cupboard and/or not sitting on a heavy steel plate, but I think it's impressive nonetheless.

Idle draw was 9.5 W measured at the DC supply, which is what you'd expect for a single TPA3255 with its supporting circuitry.

### The speaker, sub and tone controls

The old D4 had a sub out that rolled off somewhere around 200 Hz. On the Pro you can choose 60, 80 or 120 Hz for the sub and, more usefully for small speakers, take the deep bass out of the main channels as well. What do you get if you pick the same number on both knobs?

![speaker sub crossover 100ms](review-assets/speaker-sub-crossover-100ms.png)

*For the sub curves I drove the right channel into 8 Ω, left the other channel unloaded and measured at the line-level sub output*

At the 80 Hz marking I measured the speaker output’s −3 dB point at 81 Hz and the sub out’s at 78 Hz. The 60 and 120 Hz settings were close too (62 and 124 Hz on the speakers, 65 and 126 Hz on the sub). Look at the slopes though. The speaker output falls at about 24 dB/octave and the sub at about 12, so the sub carries on further above the crossover than you might have expected. These are separate electrical sweeps with their passbands lined up so you can see the shapes. How they add up in your room will depend on the speakers, sub level and phase.

One wrinkle the aligned plot hides is that engaging the sub filter raises its passband level by about 5.3 dB compared with bypass. Allow for that when setting the sub level. If your active sub already has a crossover you like, you can leave the D4’s sub knob at BP and still use its high-pass for the main speakers. Both filters work with the tone switch in bypass.

Here’s the range of the three tone controls. Each curve is relative to the initial centred setting, with the source level held fixed. There’s about 25 dB from end to end on bass at 100 Hz, 24 dB on mid at 1 kHz and 25 dB on treble at 10 kHz. That’s plenty to play with.

![tone controls](review-assets/tone-controls.png)

Centred and bypass sound like they ought to amount to the same thing. Electrically they’re quite different. With the source stopped I measured 165 µV RMS of output noise in bypass and 397 µV with the controls switched in and centred. Back at a matched 5 W that was about 88 dB SINAD in bypass against 79 dB centred, and the detents didn’t quite return the response to flat either. I’d use the switch when you don't need the EQ.

## Living with the box

It would be nice to have input names on the display instead of little graphics. RCA and coax are easy to confuse, and there are two USB selections, one for audio from the computer and another for playing files. The volume display runs from 0 to 80 in steps of varying gain. On one power cycle it remembered RCA but came back at 38 from a previous 42.

Twice the amp had me checking my connections. On one occasion S/PDIF went silent. Optical and coax were both working again after I disconnected and restored DC power and reselected each input. On another occasion the right channel on RCA showed a large third harmonic. It was still there when I swapped the two RCA feeds, but by the time I’d switched inputs and restored the normal connections the right channel was giving me 87–88 dB SINAD again at 5 W, much like the left. I don’t know which change cleared it.

There’s also some audible noise from the box itself. I heard an intermittent whine during testing, particularly with high-frequency tones. During the 40 W pink-noise run I could hear the test signal coming from the amp on the bench. My phone indicated 46 dBA at 10 cm against 33 dBA in the room. That’s a close-up reading and I haven’t checked the phone’s calibration. I haven’t pinned down which part is making the sound, but I’d take it into account if the amp were going to sit next to me on a quiet desk.

## Conclusions

At US$169 there’s a lot here to like. There are plenty of inputs and well designed tone and subwoofer controls. Power held up well on its supplied brick, with a lot of peak power and at least 20W/ch of long term power available. I’d be less keen if USB or Bluetooth were going to be my main source. There’s a sizeable gap between those two and what the rest of the amp can do.

---

[Board photographs](board-analysis.md) · [Measurement downloads](measurements/) · [Credits and licence](credits.md)
