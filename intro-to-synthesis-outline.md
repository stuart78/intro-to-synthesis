# Intro to Synthesis with VCV Rack

**Audience:** Complete beginners, with no prior synthesis knowledge assumed
**Software:** VCV Rack 2 (the standard version is free and open source)

**Framework:** the workshop sorts the parts of a synthesizer by three questions about a sound. What does it sound like (timbre), what note is it (pitch), and when does it happen (rhythm)?

### Running time

The full material takes about 2 hours 45 minutes, which is longer than a two-hour slot. There are two ways to run it:

| | One session (2 hr) | Two sessions |
|---|---|---|
| Slides 1-17 | 38 min | 38 min, session one |
| Exercises 1 and 2 | 50 min | 50 min, session one |
| Exercises 3 and 4 | cut, or 15 min if there is time | 35 min, session two |
| Breaking the paradigm | 25 min, shortened | 30 min, session two |
| Wrap-up | 5 min | 5 min each |

In a single session, cut Exercise 3. Its utility modules are most useful to people who already own a modular case, and you can cover them in conversation afterward. Keep Part 3, because re-patching the voice is what separates this workshop from a tour of a fixed synthesizer.

---

## Slide Inventory

Slides are 1-indexed here and in the on-screen navigator, and 0-indexed in the HTML (`data-slide`).

| Slide | Code | Section marker | Title | Interactive |
|-------|------|----------------|-------|-------------|
| 1 | 0 | none | Intro to Synthesis | Playable mini synth, two oscillators into a filter, live scope |
| 2 | 1 | Part 1 · Overview | Three Questions | none |
| 3 | 2 | Part 1 · Foundations | Voltage Basics | Canvas: amplitude / time / shape |
| 4 | 3 | Part 1 · Key Insight | CV = Audio | Canvas: audio rate and control rate |
| 5 | 4 | Part 1 · Timbre | Four Waveforms | Waveform selector + audio |
| 6 | 5 | Part 1 · Timbre · Pitch | Fundamentals & Overtones | Overtone + rolloff sliders, fundamental picker, odd filter, invert, hover readout + audio |
| 7 | 6 | Part 1 · Timbre | The Filter | Cutoff, resonance, type, slope + audio |
| 8 | 7 | Part 1 · Pitch | Pitch & Frequency | Piano keyboard, frequency slider, waveform picker + audio |
| 9 | 8 | Part 1 · Pitch | Noise | White/pink/brown + filter + audio |
| 10 | 9 | Part 1 · Pitch | 1 Volt per Octave | Canvas: voltage-to-note ladder, base note slider |
| 11 | 10 | Part 1 · Pitch | Controlling Pitch | Keyboard, sequencer, S&H with quantize, on a shared clock + audio |
| 12 | 11 | Part 1 · Rhythm | Clocks | Tempo slider, ×1/÷2/÷3/÷4 output buttons + audio |
| 13 | 12 | Part 1 · Rhythm | Gates & Triggers | Hold-gate and trigger buttons + audio |
| 14 | 13 | Part 1 · Rhythm | Envelopes | ADSR sliders, A/D mode, loop + audio |
| 15 | 14 | Part 1 · Dynamics | The VCA | Level slider, manual/envelope mode + audio |
| 16 | 15 | Part 1 · Modulation | The LFO | Rate, depth, shape, target + audio |
| 17 | 16 | Part 1 · Modulation | Envelope as Modulation | Attack/decay, target picker + audio |
| 18 | 17 | Part 2 · Signal Path | Building the Classic Voice | Minimoog photo |
| 19 | 18 | Part 2 · Build | Build the Voice | Seven-step builder, canvas + audio |
| 20 | 19 | After Today | Next Steps | none |

The slides describe blocks such as "oscillator" and "filter" rather than particular modules, so you can present them with hardware or with any other synthesizer. Instructions for specific modules are in this outline's hands-on sections, the talk track and the patch files.

**Use a wired audio output.** Bluetooth runs 150 to 300 milliseconds behind. On the sequencer slide that is up to a whole step, so the playhead looks ahead of the notes. The deck corrects for the latency the browser reports, but Safari does not report it. Check the output before people arrive.

Each slide has its own URL. The hash carries the slide number shown in the counter, so slide 6 is `intro-to-synthesis-slides.html#slide-6`. Refreshing the page keeps your place, and you can bookmark or link to a slide.

---

## Slide 1: Title

The title slide has the definition of subtractive synthesis and a working mini synth. The definition says that a synthesizer makes musical sound electronically, and that subtractive synthesis starts with a waveform that has many harmonics and filters some of them out.

The mini synth has two oscillators with independent waveforms, a detune control, an equal-power crossfader between them, and a lowpass filter with cutoff and resonance. A live oscilloscope on the output shows three cycles at 110 Hz.

Give the definition while the patch is running. Close the cutoff to show the filter removing harmonics, then open it again.

Leave the slide running while people arrive, so they can try the controls on the laptop.

The scope reads the actual output through an analyser and triggers on a rising zero crossing, which keeps the trace still. If someone asks about it, show one of these:

- Push the resonance past about 12 with a low cutoff. The filter's ringing appears as a ripple on top of the waveform.
- Set both oscillators to the same waveform and raise the detune from zero. The trace stops repeating identically every cycle. This is beating, and it is why detuned oscillators sound thick.

Later slides explain these controls. Waveforms are on slide 5, the filter is on slide 7, and slide 19 builds a complete voice.

---

# Part 1: Foundations

This part covers voltage, waveforms and the three questions before anyone patches a cable.

## Slide 2: Three Questions

The slide has three columns, each listing the modules that answer one question.

- Timbre (orange), what does it sound like: VCF, envelope, LFO
- Pitch (blue), what note: VCO, sequencer, keyboard
- Rhythm (green), when does it happen: clock, sequencer, gate

## Slide 3: Voltage Basics

The workshop describes every signal by three properties.

- **Amplitude** (green) is how big the signal is, measured in volts and usually quoted peak to peak.
- **Time / frequency** (blue) is how fast it repeats. 1 Hz is one cycle per second.
- **Waveshape** (orange) is how the voltage moves within each cycle. The shape sets the harmonic content.

In Eurorack, audio and bipolar CV are usually around ±5V. Envelopes and gates are usually unipolar, from 0 to 8V or 0 to 10V. These are conventions, and modules vary.

## Slide 4: CV = Audio

An audio signal and a control signal are both voltages that change over time, with no electrical difference between them. They differ in speed and in what they are used for. Audio runs from roughly 20 Hz to 20 kHz, and control signals usually run from about 0.1 Hz to 30 Hz.

The hands-on section in Part 3 depends on this, because it patches audio into control inputs and control signals into audio paths.

## Slide 5: Four Waveforms

All four waveforms play the same fundamental with different harmonics.

- **Sine** has the fundamental and no overtones.
- **Sawtooth** has every harmonic, with amplitude falling as 1/n. It sounds bright and buzzy.
- **Square** has odd harmonics only, falling as 1/n. It sounds hollow.
- **Triangle** has odd harmonics only, falling as 1/n². It sounds much softer than a square.

The "All" button overlays the four so you can compare the shapes.

## Slide 6: Fundamentals & Overtones

This slide shows why those four waveforms sound different, with the time domain on the left and the spectrum on the right. The text at the top defines the fundamental and the overtones.

The overtone slider runs from 0 to 24 and adds harmonics one at a time, so a sine gradually becomes a sawtooth. The fundamental buttons (A1, A2, C3, E3, A3, A4) show that this works at any pitch. The include buttons switch between all harmonics and odd harmonics only.

**Invert** flips the waveform vertically, so a falling sawtooth becomes a rising ramp. The spectrum and the sound stay the same, which is why a saw and a ramp sound alike.

**The rolloff slider** sets how fast the overtones get quieter as they go up, from flat through 1/n to 1/n³. It prepares people for the filter slide, where a lowpass lowers the high harmonics after the oscillator.

Three settings match classic waveforms, and the slide names each one:

| Include | Rolloff | Waveform |
|---|---|---|
| All | 1/n | Sawtooth |
| Odd only | 1/n | Square |
| Odd only | 1/n² | Triangle |

Show them in that order. Going from square to triangle moves only the rolloff slider. The sound goes from hollow to soft, and the high harmonics get quieter in the spectrum.

**Hover any bar in the spectrum** to see its harmonic number, its frequency, its multiple of the fundamental, and its amplitude as a fraction and a percentage. Hovering works anywhere in the bar's column, because the 25th harmonic is only a few pixels tall.

The readout gives both the harmonic number and the overtone number. Harmonics are counted from the fundamental and overtones from the first tone above it, so harmonic 3 is overtone 2.

Two demonstrations use the readout:

- Hover harmonic 2, then 4, then 8. Each is double the one before, so each is an octave higher. Slide 8 covers the same doubling.
- Switch to odd only and hover an even harmonic. The readout turns orange and shows that it was removed.

Allow extra time here, because the filter slide builds on it.

## Slide 7: The Filter

The canvas shows the frequency response at the top, the filtered waveform in the middle and the spectrum at the bottom. All three redraw as you move the controls.

The controls are source waveform, filter type (LP, HP, BP), slope (6, 12, 18, 24 dB/oct), cutoff (20 Hz to 15 kHz, exponential) and resonance. The audio runs a real oscillator through the matching filter.

Sweep the cutoff down and the harmonics disappear from the top. Raise the resonance to hear a peak at the cutoff.

## Slide 8: Pitch & Frequency

The slide has a two-octave piano keyboard (C3 to C5) and a logarithmic frequency slider from 20 Hz to 20 kHz. They stay in sync, so clicking a key moves the slider. The note name and frequency are shown as well.

The canvas draws the selected waveform at the chosen frequency with a bracket marking one period. Doubling the frequency halves the period.

## Slide 9: Noise

Noise contains all frequencies at once in random proportion, so it has no pitch.

- **White** noise has a flat spectrum.
- **Pink** noise falls about 3 dB per octave.
- **Brown** noise falls about 6 dB per octave.

A cutoff slider filters the result, with the waveform at the top and the spectrum and cutoff marker below. Filtered noise makes hi-hats, snares, wind and surf.

## Slide 10: 1 Volt per Octave

This slide shows how voltage sets pitch. Each added volt doubles the frequency, which is one octave up. The oscillator's tune knob sets the note at 0V, and each semitone is 1/12 V, or about 0.083 V.

The canvas shows voltages next to note names, and the base note slider shifts the whole mapping.

1V/oct is the most common standard in modular synthesizers. Buchla instruments use 1.2V per octave, and some vintage synthesizers use volts per hertz.

## Slide 11: Controlling Pitch

The slide has three pitch sources side by side. The sequencer and the sample & hold run from one shared clock.

- **Keyboard:** each key sends its own voltage. The CV trace above it records recent notes as a stepped line.
- **Sequencer:** an eight-step grid covers one C major scale from C4 to C5. Click a cell to set the pitch for that step, then press play.
- **Sample & Hold:** it takes a random voltage on each clock pulse. By default the voltages are not quantized, so the pitches fall anywhere in the octave. **Quantize** moves each voltage to the nearest note in C major.

The lines behind the staircase are the twelve semitones from C4 to C5. The C major notes are solid and labelled, and the other five are faint. With Quantize on, each sample also shows a hollow marker at the original voltage, joined by a dashed line to the note it was moved to.

Run the sample & hold without quantizing first, then turn Quantize on while it plays. Exercise 2 repeats this with a quantizer module.

## Slide 12: Clocks

A clock is a steady stream of pulses. The slide shows a clock running at one pulse per beat and three dividers that count it.

The canvas has a row each for ×1, ÷2, ÷3 and ÷4 over 12 beats, with a playhead. The output buttons turn each row's click on and off, and only ×1 is on when the slide opens. The tempo slider runs from 40 to 240 BPM, and the canvas shows the tempo in hertz above the rows.

Cover these points in order:

1. Dividing BPM by 60 gives hertz, so 120 BPM is 2 Hz.
2. Sequencers that play sixteenth notes are usually clocked at four pulses per beat, which is 8 Hz at 120 BPM.
3. A divider counts incoming pulses, so its outputs stay in time with the clock.
4. ÷3 and ÷4 land together on beat 1 and again 12 beats later, which makes a polyrhythm.
5. A pulse into a reset input sends a sequencer or divider back to its first step.

The slide leaves out swing, clock multipliers and MIDI clock. The [Clocks chapter](https://signalfunctionset.com/synthesis/clocks/) on signalfunctionset.com covers them.

## Slide 13: Gates & Triggers

A gate stays high while a key is held. A trigger is a pulse of roughly 1 to 10 ms that marks the start of an event.

Hold the gate button and the sound switches on and off at once. The envelope slide shows how to shape the start and end of the note.

## Slide 14: Envelopes

The slide has a full ADSR, an A/D mode for percussion, and a loop toggle. There are sliders for attack, decay, sustain level and release. The canvas draws the gate at the top and the envelope below it, with a playhead that follows the live trigger.

Short attack and decay with no sustain make a pluck. Slow attack with high sustain makes a pad.

## Slide 15: The VCA

A VCA multiplies a signal by a control voltage, so other modules can set its level.

Manual mode holds a fixed level. In envelope mode the envelope sets the level, so each trigger makes a separate note. Without a VCA the oscillator sounds continuously.

## Slide 16: The LFO

An LFO is an oscillator that runs too slowly to hear as a pitch, and it is used as a control signal.

The controls are rate, depth, shape (sine, triangle, square) and target (pitch, filter, amp). Sent to pitch, the LFO makes vibrato. Sent to the filter it makes a wah effect, and sent to amplitude it makes tremolo. Point out that the LFO is the same each time and the name comes from the destination.

## Slide 17: Envelope as Modulation

An LFO repeats, and an envelope runs once per note. The slide has attack and decay sliders and a target picker.

- Filter: the brightness rises and falls on each note, which makes a subtractive pluck.
- Pitch: the note bends up an octave and back down, which is useful for toms.
- Amp: this matches the VCA slide.

An envelope can control any input that accepts a control voltage.

---

# Part 2: Building the Classic Voice

This part builds the Minimoog's signal path in VCV Rack and explains what each block does.

## Slide 18: Building the Classic Voice

The Minimoog was released in 1970. It has three oscillators into a mixer, a ladder filter and two contour generators, wired inside the instrument so it needs no patch cables. Many synthesizers since have used a version of this signal path.

The Minimoog's contour generators have attack, decay and sustain controls, with a switch that makes the release use the decay time.

## Slide 19: Build the Voice

The slide assembles the classic voice in seven steps, with audio at every step. People watch the patch grow on screen and then build it themselves in Exercise 1.

| Step | Path | Concept | What it sounds like |
|---|---|---|---|
| 1 | VCO to Out | Waveshape | A continuous note. Switching waveforms changes the timbre. |
| 2 | + VCF | Timbre | The same note with fewer high harmonics. |
| 3 | + Pitch source | Pitch | The pitch changes on each step, and the sound never stops. |
| 4 | + Envelope | Contour | The same as step 3. |
| 5 | + VCA | Dynamics | Separate notes. |
| 6 | + LFO to VCF | Modulation | The brightness moves up and down. |
| 7 | + Envelope to VCF | The voice | Each note starts bright, and the patch is complete. |

Pause on two of the steps.

**At step 4, ask what changed.** The envelope appears on the diagram with no cable on its output, and the audio stays the same. The envelope needs something to control, and step 5 adds it.

**At step 5, let it play for a while.** The envelope now opens and closes the VCA, so the continuous sound becomes separate notes.

You can step backward as well as forward, so go back whenever someone misses something. The waveform buttons work at every step. Use them at step 7 to show that the oscillator's waveform still affects the finished voice.

### Hands-on: the exercise patches

Each exercise patch has the modules laid out and **no cables**, so people make every connection themselves. Each rack has a Notes module with the brief in it.

Each exercise builds on the one before, so the racks are cumulative. Open the next file rather than editing the previous one.

## Exercise 1: Basic Voice (25 min)

`Patches/1 - Basic Voice.vcv`

On the rack: VCO, VCF, VCA-1, ADSR, LFO, VCMixer, Mult, Scope, Audio.

Build the voice one stage at a time, and check the sound after each cable:

1. Patch the VCO output to Audio, and try each of the four waveform outputs.
2. Insert the VCF. Sweep the cutoff, then raise the resonance and sweep again.
3. Patch the ADSR to the VCF cutoff CV input, so the envelope controls the brightness.
4. Put the VCA after the VCF, with the envelope controlling it, to get separate notes.

The Notes module asks **how you can play this patch without a sequencer or a keyboard**. Let people try it before you show them. One answer is a square wave from the LFO into the ADSR gate, which uses the LFO as a clock.

Show people the Mult and the VCMixer. VCV lets you stack cables on one output, but hardware needs a mult or a mixer, so using them here is good practice.

If someone hears nothing, check the Audio device first.

```
Gate ──→ ADSR ──┬──→ VCF (cutoff CV)
                └──→ VCA (level CV)

VCO ──→ VCF ──→ VCA ──→ Audio
```

This rack has one ADSR for both destinations, so the filter and the volume move together. Add a second one from the module browser if someone wants to shape them separately.

## Exercise 2: Pitch & Rhythm (25 min)

`Patches/2 - Pitch and Rhythm.vcv`

This rack adds a row of control modules: MIDI to CV, SEQ-3, Random, a second LFO, Process and a Quantizer.

- **MIDI to CV** connects an external keyboard or the computer keyboard. Patch CV to V/OCT and the gate to the ADSR.
- **SEQ-3** is an eight-step sequencer with three CV rows, a gate per step, and its own clock. Patch row one to V/OCT and the trigger output to the ADSR. Program a bass line, then turn off some gates to make rests.
- **One clock for the patch.** Patch the second LFO's square output to the SEQ-3 Clock input. SEQ-3 moves one step per LFO cycle and its own clock stops. At 2 Hz it runs at 120 steps per minute. Then patch the SEQ-3 Clock output to the Process Gate input, so the sample & hold follows the same clock.
- **A divided clock.** SEQ-3's output for step 1 goes high once per eight steps, so it works as a ÷8 output.
- **Random into Process.** Patch Random to the Process voltage input. The sample & hold output gives a new random voltage on each clock pulse, as on slide 11.
- **Quantizer.** Play the random voltages without it first, then add it between Process and V/OCT to move them to a scale.

## Exercise 3: Modulation & Variation (20 min)

`Patches/3 - Modulation and Variation.vcv`

This rack adds routing and utility modules.

- **Sequential switches (1→4, 4→1)** send one signal to up to four destinations in turn, or choose between several sources in turn.
- **Mutes** turn signals off and on by hand, which is useful in live performance.
- **8VERT** attenuates and inverts. Spend extra time here, because most modulation needs to be reduced before it suits its destination. The small arrows show that inputs are normaled to the next channel down, so one signal can feed several destinations at different amounts from a single cable.
- **Noise** into the filter makes percussion, and noise into the sample & hold gives random voltages.

The rack also contains Chorus, Flanger, Phaser and Reverb from VCV Pro, which this exercise does not use. See the note under Exercise 4.

## Exercise 4: Effects (15 min)

`Patches/4 - Effects.vcv`

This is the same rack with Delay, Chorus, Flanger, Phaser and Reverb.

**Only the Delay is in the free version of Rack.** Chorus, Flanger, Phaser and Reverb belong to VCV Pro, which comes with the paid Rack 2 Pro, so they may not load for people on the free version. For a free reverb, ask people to add Plateau by Valley from the VCV Library before the workshop.

Let people experiment. If the group wants a task, run the VCA output through the delay with the feedback high enough to self-oscillate, then modulate the delay time.

---

# Part 3: Breaking the Paradigm

This part re-patches the voice in ways the Minimoog's fixed wiring does not allow.

## Slide 20: Next Steps

The closing slide has three columns of free or low-cost ways to continue.

**Start for free.** VCV Rack is the software from the exercises. Its library has versions of hardware by Befaco, Mutable Instruments, 4ms, ALM/Busy Circuits, Bastl and Erica Synths, so people can try a module before buying it. The Signal Function Set modules are listed last.

**Borrow the hardware.** Synth Library members can borrow a Moog Mother-32, an Instruo Seashell, a Korg Monologue, a Make Noise 0-Coast and several Pittsburgh Modular instruments. Check that the list is still accurate before each workshop.

**Keep reading.** Introduction to Sound Synthesis is the full guide on signalfunctionset.com. The books are Welsh's Synthesizer Cookbook for patches, Allen Strange for theory, and Omri Cohen's cookbooks for VCV Rack.

Leave this up while people pack away and ask questions. The slide shows all three web addresses: vcvrack.com, synthlibraryportland.org and signalfunctionset.com/synthesis.

### Hands-on: breaking it

Use the Exercise 3 or 4 rack, and add a second VCO from the module browser before you start.

## Breaking pitch (10 min)

The Minimoog's pitch usually came from its keyboard, as separate equal-tempered notes.

- Patch an LFO into V/OCT. A slow LFO makes vibrato, and a faster one sounds like a siren.
- Patch noise into Process and the sample & hold output into V/OCT for random pitches. Add the quantizer and take it out again so people can hear what it does.
- Raise the LFO to audio rate. People stop hearing the pitch move and hear a change in timbre. This is frequency modulation, or FM.

## Breaking timbre (10 min)

The Minimoog patch starts with a bright waveform and filters it.

- Patch the second VCO into the first VCO's FM input. This adds frequencies that were not in the original waveform.
- Patch an audio-rate signal into the VCF cutoff CV, which also adds new frequencies.
- Raise the resonance until the VCF self-oscillates as a sine, unplug the oscillator, and sequence the filter cutoff. The filter is now the sound source.
- Patch one audio signal into the VCA's input and another into its CV for amplitude modulation. Ring modulation needs a module from the library, so mention it unless you have spare time.

## Breaking rhythm (10 min)

The Minimoog has no sequencer, so the player's hands set its rhythm. Exercise 2 added a sequencer and a clock.

- Unplug the SEQ-3 **Clock** input so it uses its own clock, and turn up its Tempo CV knob. Patch a slow LFO or a slow random voltage into the **Tempo** input, and the tempo drifts.
- Patch a SEQ-3 CV row into its own **Tempo** input, so each step's value sets how long that step lasts.
- Run the gates through the 1→4 sequential switch so that successive triggers go to different destinations.
- Send the gate to two envelopes with different shapes, one for the filter and one for the amplitude.

Use the Tempo input for the first two, and not the Clock input. The Clock input moves one step per rising pulse and ignores the size of the voltage. If a CV row is patched to it, the sequence stops, because the row's voltage only changes when the sequencer steps.

## If there is time left

`Patches/5 - Designers.vcv` is a rack of third-party modules with a Notes panel for each maker: 4ms, Audible Instruments (VCV's versions of the Mutable Instruments modules, renamed), Befaco, Valley, Vult and Signal Function Set. It is useful when people ask what to install or buy next. People need to add these plugins from the VCV Library before they open it.

`Patches/6 - Connecting to Hardware.vcv` is the only file that is already patched. It has MIDI Thing V2 and a 16-channel audio interface, for people who want to connect VCV to hardware.

---

## Wrap-up (5 min)

| Question | Minimoog | Modular |
|---|---|---|
| What note? | Keyboard | Sequencer, LFO, noise, another oscillator |
| What does it sound like? | Subtractive filtering | FM, ring modulation, waveshaping, self-oscillation |
| When? | The player's hands | Clocks, dividers, self-patching |

### Where to go next

- Mixing several voices, and polyphony
- Third-party modules and the VCV library
- Generative and self-playing patches
- Getting signals in and out of hardware

### Resources

- [Introduction to Sound Synthesis](https://signalfunctionset.com/synthesis/), the interactive guide on signalfunctionset.com
- The VCV Rack manual and module library
- Omri Cohen's YouTube channel, for VCV Rack tutorials
- *Patch & Tweak* by Kim Bjørn
- Learning Modular (learningmodular.com)

---

## Module list

Exercises 1 to 3 use only VCV Fundamental and Core modules, which come with the free version of Rack. The racks for Exercises 3 and 4 also contain four VCV Pro effects, marked below.

| Role | Module | First used |
|---|---|---|
| Oscillator | VCO | Exercise 1 |
| Filter | VCF | Exercise 1 |
| Amplifier | VCA-1 | Exercise 1 |
| Envelope | ADSR | Exercise 1 |
| LFO | LFO | Exercise 1 |
| Mixer / mult | VCMixer, Mult | Exercise 1 |
| Scope | Scope | Exercise 1 |
| Audio output | Audio 2 | Exercise 1 |
| Keyboard input | MIDI to CV | Exercise 2 |
| Sequencer | SEQ-3 | Exercise 2 |
| Clock | LFO (square output), or the clock inside SEQ-3 | Exercise 2 |
| Random / S&H | Random, Process | Exercise 2 |
| Quantizer | Quantizer | Exercise 2 |
| Routing | Sequential Switch 1→4 and 4→1, Mutes, 8VERT | Exercise 3 |
| Noise | Noise | Exercise 3 |
| Delay | Delay | Exercise 4 |
| Other effects | Chorus, Flanger, Phaser, Reverb (**VCV Pro, paid**) | Exercise 4 |

For Part 3, add a second VCO from the browser. Fundamental has no clock divider, so anyone who wants one can add a module from the library, such as Count by Signal Function Set.

## Patches

| File | Cables | Use |
|---|---|---|
| `1 - Basic Voice.vcv` | none, patched live | Exercise 1 |
| `2 - Pitch and Rhythm.vcv` | none, patched live | Exercise 2 |
| `3 - Modulation and Variation.vcv` | none, patched live | Exercise 3, and the Part 3 experiments |
| `4 - Effects.vcv` | none, patched live | Exercise 4 |
| `5 - Designers.vcv` | none | Third-party module tour, if time allows |
| `6 - Connecting to Hardware.vcv` | pre-patched | Hardware I/O, if anyone asks |
