# Drum & Bass / Jungle FX for the EP-2350

*Two sides of underground breakbeat culture.* From the aggressive low-end pressure of modern Drum & Bass to the dusty pirate-radio atmosphere of classic Jungle. Twelve original effects, twelve original sounds, and a dedicated performance-FX arsenal for the Teenage Engineering **EP-2350 FX-MIC**. By **Nola Drift**.

📖 **[Guide, previews and install help on the FX-MIC hub](https://sammibabe666.github.io/unofficial-TE-FX-mic-hub/drum-bass-jungle.html)**

| Pack | | Effects | Sounds |
|---|---|---|---|
| **Bassline Warfare** | *Break the system. Move the low end.* Modern Drum & Bass. | 4 | 4 |
| **Concrete Rainforest** | *Old breaks. New ghosts.* Classic Jungle, home of **Jungle Chopper**. | 4 | 4 |
| **Jungle FX Arsenal** | *Four weapons from the underground.* Rewind, air-horn, laser zap and riser hits. | 4 | 4 |

## Downloads

- [`Downloads/Bassline-Warfare.zip`](Downloads/Bassline-Warfare.zip)
- [`Downloads/Concrete-Rainforest.zip`](Downloads/Concrete-Rainforest.zip)
- [`Downloads/Jungle-FX-Arsenal.zip`](Downloads/Jungle-FX-Arsenal.zip)
- [`Downloads/Drum-Bass-Jungle-Complete.zip`](Downloads/Drum-Bass-Jungle-Complete.zip): all three, each in its own folder

Previews: [`Previews/`](Previews). The two pack previews play each pack's own sounds through offline software approximations of each position, not the mic's own DSP: the mic will sound different. The arsenal preview plays the four hits dry.

## Install

Only one pack fits on the mic at a time.

1. Unzip a pack.
2. Connect the FX-MIC with USB-C and power it on. The **fx-mic** disk appears.
3. Back up what's on the disk first (the hub's [Installation Assistant](https://sammibabe666.github.io/unofficial-TE-FX-mic-hub/#assistant) can make the backup for you).
4. Copy `config.json` and `1.wav`–`4.wav` from the pack folder to the **root** of the disk. Leave `fx/`, readmes and anything else off the mic.
5. Eject. The mic restarts with the pack loaded.

Orange button: the mic's own clean position, then positions 1–4 are this pack's effects. White button: the four sounds.

**Jungle FX Arsenal**: copy the five files in `Jungle-FX-Arsenal/install-ready/`. That pack is named JUNGLE FX ARSENAL on the mic: its own four sound-system effects (Sound System, Dub Siren, Rewind, Drop Zone) with the four hits on the white button. The named files (`rewind.wav` etc.) are the same sounds, for ND FX Maker, Sample Forge or your own packs.

## Bassline Warfare: Drum & Bass

*Break the system. Move the low end.* Industrial black, deep red, a warehouse system under pressure.

| # | Effect | What it does | Handle | Shake | LFO |
|---|---|---|---|---|---|
| 1 | **SUB PRESSURE** | Low-end vocal pressure: bass shelf and warm saturation into a dark filter. Handle thickens the bass colour, shake punches a pressure accent. | saturation mix 0.20 → 0.70 (bass colour) | low EQ gain +0.5 (pressure accent) | lowpass cutoff ±0.05, sine, speed 0.36 |
| 2 | **REESE MUTATION** | Detuned double, low ring growl and a moving resonant band, Reese-style. Handle deepens the metallic modulation, shake knocks it unstable. | ring-mod mix 0.12 → 0.52 (modulation depth) | ring frequency 55 → 235 (unstable growl) | EQ band ±0.2, sine, speed 0.72 |
| 3 | **BREAKNECK** | Square (on/off) gate on the dry voice over short repeats. Handle speeds up the gate, shake bursts the stutter. No tempo sync: tune by ear. | lfo speed 5.73 → 8.0 (handle → lfo speed, depth 2.27): a faster gate | delay feedback 0.32 → 0.64 (stutter burst) | delay dry level 0 ↔ 1, square, speed 5.73 |
| 4 | **SIGNAL OVERLOAD** | Radio-band distortion with an industrial honk. Handle drives the distortion, shake cuts in transmission interference. | distortion amount 18 → 30 | ring mix 0 → 0.45, frequency 2400 (interference; ring is off at rest) | highpass ±0.05, random, speed 3.0 (radio flutter) |

| File | Sound | Play mode | Description |
|---|---|---|---|
| `1.wav` | bass-warning | oneshot | Synthesised sub-bass impact: a short metallic warning swell, then a sub hit with added harmonics so it still reads on small speakers. |
| `2.wav` | signal-burst | oneshot | Synthesised data-burst transmission: modem-style chirps and bit noise through a distorted radio band, with squelch clicks and short repeats. |
| `3.wav` | rave-siren | oneshot | Rising and falling synthesised saw siren with an echo. |
| `4.wav` | break-injection | startstop | Original synthesised 2-bar breakbeat-inspired loop at 172 BPM (synthesised kick, snare, ghost notes and hats; no sampled breaks). Loops seamlessly. |

## Concrete Rainforest: Jungle

*Old breaks. New ghosts.* Deep jungle green, dusty amber, a pirate-radio transmission from the golden age of Jungle.

| # | Effect | What it does | Handle | Shake | LFO |
|---|---|---|---|---|---|
| 1 | **DUSTY BREAKS** | Warm tape colour: soft saturation, low-mid weight, dark top and slow wow. Handle degrades the tape, shake drags the pitch like a stretched cassette. | saturation mix 0.25 → 0.75 (degradation) | harmony pitch 1.00 → 0.97 (tape drag) | harmony pitch ±0.004, sine, speed 0.5 (wow) |
| 2 | **PIRATE FREQUENCY** | Narrow-band radio voice with transmission hiss and fading signal. Handle tunes from clear to degraded, shake hits an interference burst. | highpass 0.08 → 0.48 (clear → narrow radio) | ring mix 0.03 → 0.43 (interference burst) | lowpass ±0.06, random, speed 4.0 (fading signal) |
| 3 | **DUB CANOPY** | Dub echoes with filtered feedback and spring reverb. Handle opens the echo depth, shake throws an echo accent. | echo level 0.30 → 0.80 | echo feedback 0.39 → 0.59 (echo accent) | echo lowpass ±0.1, sine, speed 0.17 (slow dub sweep) |
| 4 | **JUNGLE CHOPPER** | Signature. A random-step gate chops your live voice over short repeats: cut, repeat, rearrange. Handle speeds up the chops, shake fires a stutter burst. | lfo speed 5.5 → 8.0 (handle → lfo speed, depth 2.5): faster chops | delay feedback 0.38 → 0.64 (stutter burst) | delay dry level 0 ↔ 1, random steps, speed 5.5 |

| File | Sound | Play mode | Description |
|---|---|---|---|
| `1.wav` | rainforest-break | startstop | Original synthesised 2-bar jungle break at 165 BPM, swung, tape-darkened, with synthesised crackle. Loops seamlessly. |
| `2.wav` | tuning-dial | oneshot | AM dial sweep through static and heterodyne whistles past three stations, landing on a beeping station ident with a fading signal. |
| `3.wav` | dub-siren | oneshot | Four falling square-wave "pew" siren hits through a dub echo. |
| `4.wav` | sub-boom | oneshot | Tuned synthesised sub that glides down an octave. |

## Jungle Chopper: signature effect

*Cut. Repeat. Rearrange. Rewind.*

Jungle Chopper turns the mic into a vocal performance instrument: a gate opens and shuts on your **live voice** in uneven random steps while a short delay repeats what got through, so phrases come out cut up, stuttered and rearranged. The handle speeds up the chops (handle → LFO speed); a shake fires a stutter burst (more delay feedback).

### What the EP-2350 can and can't do

Checked against teenage engineering's [EP-2350 guide](https://teenage.engineering/guides/ep-2350) and the hub's validator:

| Capability | On the EP-2350? |
|---|---|
| Live input buffering, freeze, capturing and retriggering your voice | **No.** The guide documents none of these. |
| Repeating captured vocal fragments | **No** true capture. A DELAY with feedback repeats the incoming signal, which is what Jungle Chopper uses. |
| Rhythmic gating | **Yes, by modulation**: an LFO with the `square` (on/off) or `random` shape on the DELAY's dry level. |
| Pitch | **Yes**: HARMONY (a pitched copy of the voice, 0.5–2.0) and the SAMPLE pitch (−24 to +24). Jungle Chopper doesn't use pitch. |
| Sample playback | **Yes**: four WAVs on the white button, `oneshot`, `hold` or `startstop`. Samples run through the effect chain too (SAMPLE is the first block in every position here). |
| BPM sync | **No.** Rates are fixed numbers. |

So there are two different things here, and they're complementary, not the same:

- **Live chopping** (Jungle Chopper): processes the microphone signal as you speak, in real time.
- **Triggered sounds** (the white button): plays prerecorded WAVs, such as the Jungle FX Arsenal hits or the pack's breaks. With Jungle Chopper selected, a triggered sound goes through the same gate, so you can chop a break or a riser live too. Tapping a sample repeatedly gives you hand-played retriggers.

### Jungle Chopper characters

The pack's position 4 is the **STUTTER** character. Three more characters are in `Concrete-Rainforest/fx/jungle-chopper-characters/` as single-position files: pick them in [ND FX Maker](https://sammibabe666.github.io/unofficial-TE-FX-mic-hub/build.html) on the hub (under "jungle chopper characters"), or paste one over position 4 in `config.json` (each is validated in that slot).

| # | Effect | What it does | Handle | Shake | LFO |
|---|---|---|---|---|---|
| 1 | **JUNGLE CHOPPER** | Signature. A random-step gate chops your live voice over short repeats: cut, repeat, rearrange. Handle speeds up the chops, shake fires a stutter burst. | lfo speed 5.5 → 8.0 (handle → lfo speed, depth 2.5): faster chops | delay feedback 0.38 → 0.64 (stutter burst) | delay dry level 0 ↔ 1, random steps, speed 5.5 |
| 2 | **JC MACHINE GUN** | Jungle Chopper character: hard square (on/off) gate, almost no tail, punchy grit. Handle speeds up the gate, shake overdrives the burst. | lfo speed 6.5 → 8.0 (handle → lfo speed, depth 1.5) | distortion amount 6 → 26 | delay dry level 0 ↔ 1, square, speed 6.5 |
| 3 | **JC GHOST REPEAT** | Jungle Chopper character: a sawtooth fade on the voice, longer echoes and a spring tail. Handle adds ghosts, shake throws the echoes. | echo feedback 0.28 → 0.59 (more ghosts) | echo level 0.40 → 0.80 (echo throw) | delay dry level ±0.5, sawtooth, speed 2.75 |
| 4 | **JC RAVE CUT** | Jungle Chopper character: random-step cuts with a resonant band and glitch ring on demand. Handle speeds the cuts, shake glitches the transition. | lfo speed 5.5 → 8.0 (handle → lfo speed, depth 2.5) | ring mix 0 → 0.5, frequency 1800 (glitch; ring is off at rest) | delay dry level 0 ↔ 1, random steps, speed 5.5 |

## Jungle FX Arsenal

*Four weapons from the underground.* Non-vocal performance hits for jungle and drum & bass sets, synthesised from scratch. Each starts instantly and peaks at −1 dBFS.

| File | Install-ready as | Phrase |
|---|---|---|
| `rewind.wav` | `1.wav` | A jungle break spun backwards, speeding up, into a tape stop. For rewinds and transitions. |
| `air-horn.wav` | `2.wav` | Three synthesised brass blasts (a detuned saw stack), the last one falling in pitch. Not a sampled horn. |
| `laser-zap.wav` | `3.wav` | Three fast falling FM zaps with short repeats. |
| `riser.wav` | `4.wav` | Filtered noise and a rising saw that build into a short impact. For drops. |

All four play `oneshot` in the install-ready pack. The install-ready pack has its own four effects built around the hits (every hit goes through the selected effect):

| # | Effect | What it does | Handle | Shake | LFO |
|---|---|---|---|---|---|
| 1 | **SOUND SYSTEM** | Big rig on a sound system: sub weight, a short slapback off the walls and a springy dance-hall room. | room level 0.25 → 0.65 (fills the hall) | slap level 0.25 → 0.65 (throws the slap) | none |
| 2 | **DUB SIREN** | Frequency-shifted wobble like a dub siren riding the voice. | shift 0 → 400 Hz (into a squeal) | distortion mix 0.15 → 0.60 | shift ±40 Hz, sine, speed 0.8 (siren wobble) |
| 3 | **REWIND** | A pitched copy that spins down like a selector pulling the record back. | harmony pitch 1.0 → 0.5 (an octave down) | dry voice 0.6 → 0 (tape-stop gasp) | harmony pitch ±0.02, sawtooth, speed 2.0 (spin) |
| 4 | **DROP ZONE** | Build-up filter for risers: starts thin, opens the low end for the drop. | highpass 0.55 → 0.03 (the drop) | distortion amount 6 → 26 (slam) | highpass ±0.04, sine, speed 0.25 |

Try the riser through Drop Zone (push the handle on the impact) or the air horn through Sound System.

## Tempo

The mic has no tempo sync, and the guide gives **no unit** for LFO speed or delay time. The values below were chosen assuming speed ≈ cycles per second and time ≈ seconds, the same assumption the hub's other packs make. They are intended targets, not hardware-verified timings: tune by ear on your mic.

- **SUB PRESSURE**: any (slow filter breathing)
- **REESE MUTATION**: any (slow resonance sweep)
- **BREAKNECK**: intended for 170–176 BPM: speed 5.73 aims at 8th notes and delay time 0.087 at 16ths around 172 BPM, if speed is cycles/second and time is seconds (the guide gives no units). Tune by ear.
- **DUB CANOPY**: intended for 160–170 BPM: delay time 0.273 aims at a dotted 8th around 165 BPM if time is in seconds (guide gives no unit). Tune by ear.
- **JUNGLE CHOPPER**: intended for 160–170 BPM: speed 5.5 aims at 8th notes and delay time 0.091 at 16ths around 165 BPM, assuming cycles/second and seconds (the guide gives no units). Tune by ear.
- **JC MACHINE GUN**: intended for 160–170 BPM: speed 6.5 → 8.0, a faster gate than STUTTER (guide gives no unit; tune by ear)
- **JC GHOST REPEAT**: intended for 160–170 BPM: speed 2.75 and delay time 0.182 aim at quarter-note fades and 8th-note echoes around 165 BPM, assuming cycles/second and seconds. Tune by ear.
- **JC RAVE CUT**: intended for 160–170 BPM (speed 5.5 → 8.0; tune by ear)

Every other effect works at any tempo.

## Technical notes

- Every `config.json` and effect file uses only the blocks and parameters in the EP-2350 guide (sections 7.3–7.11) and passes the hub's two validators (ND Custom FX Forge's and the Recovery & Safety Center's): four presets, SAMPLE in every chain with a trigger, every handle/shake/LFO target inside its documented range, LFO shapes from the guide's four.
- Handle → LFO speed (`"target": "lfo"`) is documented in the guide; Breakneck and Jungle Chopper use it to speed up the gate. Handle → LFO speed never takes an LFO above 8.0.
- Feedback safety: with the handle fully pushed, a shake at its peak and the LFO at its top, every DELAY stays at echo ≤ 0.6 and echo + cross-feed ≤ 0.75, and every REVERB at time ≤ 0.75 and wet ≤ 0.6, so repeats and tails always die away instead of building up or ringing on by themselves.
- Samples: WAV, 22,050 Hz, mono, 16-bit PCM (the guide allows 8/16/24-bit or 32-bit float, mono or stereo, up to 96 kHz). Peaks at −1 dBFS, no clipped samples.
- Storage (the guide says about 1 MB in total), counted in 4 KB blocks like the hub's tools:
  - Bassline Warfare: 428 KB of about 960 KB usable (44%)
  - Concrete Rainforest: 492 KB of about 960 KB usable (51%)
  - Jungle FX Arsenal (install-ready): 368 KB of about 960 KB usable (38%)
- Every sound is synthesised from scratch in code (oscillators, noise and filters): no samples from records, no recorded voices.
- **Not tested on hardware.** These files were checked against the guide and the hub's validators, not on a physical EP-2350. If something behaves differently on your mic, the [Recovery & Safety Center](https://sammibabe666.github.io/unofficial-TE-FX-mic-hub/recovery.html) will help you back out.

## Licence

Sounds and presets: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Free for any music, including commercial releases. Please credit "Nola Drift".

Unofficial fan project. EP-2350 and FX-MIC are products of Teenage Engineering; these packs are not made, endorsed or supported by them.

## Compliance

Self-audited for intellectual property, licensing and trademark issues on 14 December 2026: see [COMPLIANCE_AUDIT.md](COMPLIANCE_AUDIT.md).
