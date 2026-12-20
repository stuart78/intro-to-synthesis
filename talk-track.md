# Intro to Synthesis: Talk Track

These are speaker notes for each slide, followed by the VCV Rack walkthrough. Times are rough targets.

**Use a wired output.** Bluetooth runs 150 to 300 ms behind, which is enough for the sequencer playhead to look a step ahead of the sound. The deck corrects for the delay the browser reports, but Safari does not report one.

---

## Slide 1: Title
**~1 min** (leave this running while people arrive)

*(Press Listen before anyone sits down.)*

Welcome to Intro to Synthesis. By the end of today you'll have patched a complete synthesizer voice and changed it into something else. You don't need any experience.

You're hearing two oscillators, a control that blends between them, and a filter. The scope shows the waveform coming out. We'll build a patch like this one today.

*(Sweep the cutoff down while you talk.)*

People can try two things while everyone arrives:

- Turn the resonance up and bring the cutoff down. The extra ripple on the waveform is the filter ringing at its cutoff frequency. The filter slide covers resonance.
- Set both oscillators to Saw and raise the detune from zero. The sound gets thicker and the trace stops repeating exactly, because the two oscillators drift in and out of phase. This is called beating.

Once people are seated, give the definition over the running patch:

A synthesizer makes musical sound electronically. There are many ways to do it, including FM, additive, wavetable, physical modelling and sampling. Today we're doing subtractive synthesis: you start with a waveform that has many harmonics, and you filter some of them out.

*(Sweep the cutoff all the way down, then back up.)*

We start with a bright sound because the filter works on the harmonics the oscillator produces. If the oscillator doesn't produce a harmonic, the filter has nothing to let through at that frequency.

---

## Slide 2: Three Questions
**~2 min**

We'll sort the parts of a synthesizer by three questions about a sound.

**Timbre** is what it sounds like: bright, dark, hollow or buzzy. The filter, envelope and LFO shape it.

**Pitch** is what note it plays. The oscillator produces the pitch, and a keyboard or sequencer sets which note.

**Rhythm** is when it happens: when each note starts and stops. Clocks, sequencers and gates control the timing.

We'll cover modules for all three today.

---

## Slide 3: Voltage Basics
**~2 min**

Modules in a modular synth send each other voltages. We describe those voltages by three properties.

**Amplitude** is how big the signal is, measured in volts. A bigger audio signal is louder, and a bigger control signal moves its target further.

**Frequency** is how fast the signal repeats, measured in hertz, or cycles per second. At 1 Hz the signal completes one cycle every second. At 440 Hz it completes 440, which we hear as the note A.

**Waveshape** is how the voltage moves within each cycle. A smooth curve sounds different from a sharp edge, because the two contain different harmonics.

---

## Slide 4: CV = Audio
**~2 min**

Audio signals and control signals are both voltages that change over time. There is no electrical difference between them.

*(Point to the canvas.)* The blue signal is at audio rate, repeating hundreds of times a second. The orange one is a control signal at 2 cycles a second.

They differ in speed and in what we use them for. Audio runs from about 20 Hz to 20,000 Hz, which is the range we hear. Control signals usually run below about 30 Hz, and we use them to move settings on other modules.

On a modular synth you can patch most outputs into most inputs. You can use an audio oscillator as a control signal, and you can speed up an LFO until you hear it as a note.

---

## Slide 5: Four Waveforms
**~3 min**

Most oscillators offer these four basic waveforms.

*(Click through each and play it.)*

**Sine** is one frequency with no overtones. It sounds smooth, a little like a flute in its upper register.

**Sawtooth** has every harmonic, even and odd. It sounds bright and buzzy, and it suits brass and string sounds. Many subtractive patches start with it because the filter has harmonics to work on across the whole range.

**Square** has only odd harmonics. It sounds hollow, like a clarinet or an early video game.

**Triangle** also has only odd harmonics, but they fall off much faster than a square wave's. It sounds soft, close to a sine.

All four play the same pitch. The difference you hear is timbre.

---

## Slide 6: Fundamentals & Overtones
**~4 min** (the filter slide builds on this one)

This slide shows why those four waveforms sound different.

Most pitched sounds are several frequencies added together. The lowest is the **fundamental**, which sets the note you hear.

The tones above it are **overtones**. In these waveforms each one is at a whole-number multiple of the fundamental. If the fundamental is 100 Hz, the overtones are at 200, 300, 400 and so on.

*(Hover a few bars in the spectrum.)* Hovering a bar shows its frequency, its multiple of the fundamental, and its level compared with the fundamental.

You'll hear both "harmonic" and "overtone", and they are counted from different places. Harmonic 1 is the fundamental, so harmonic 3 is the 2nd overtone. The readout shows both numbers.

*(Raise the overtones, then hover harmonics 2, 4 and 8.)* Each of these is double the one before, so each is an octave higher. The Pitch & Frequency slide comes back to this.

*(Set the overtones slider to 0.)* With no overtones, the waveform is a sine.

*(Slowly raise the overtones.)* Each added overtone makes the tone brighter and changes the shape of the wave.

*(Play audio at a few different settings.)*

A sawtooth has all of the harmonics, a square has the odd ones, and a sine has only the fundamental. A filter changes the timbre by lowering some of them.

*(Toggle All / Odd only.)* Without the even harmonics, the tone is hollow like a square wave. Adding them back fills it in.

*(Press Invert.)* The falling sawtooth is now a rising ramp. The spectrum and the sound are the same. Some synths label this waveform "saw" and others label it "ramp".

The **rolloff** slider sets how fast the overtones get quieter as they go up.

*(All harmonics, rolloff 1/n.)* When every harmonic's level is one divided by its number, the result is a sawtooth.

*(Switch to Odd only.)* The same rolloff with only odd harmonics makes a square.

*(Drag the rolloff to 1/n².)* A steeper rolloff makes a triangle.

Do the last move again. Going from square to triangle keeps the same pitch and the same set of harmonics. The high harmonics get quieter, and the sound goes from hollow to soft. A lowpass filter also lowers the high harmonics, and it does so after the oscillator.

---

## Slide 7: The Filter
**~3 min**

The filter, or VCF, removes frequencies from a signal.

It has two main controls. **Cutoff** sets the frequency where it starts to work, and **resonance** boosts the frequencies around the cutoff.

*(Start with sawtooth, lowpass, cutoff fully open.)* With the cutoff fully open, nearly every harmonic passes through.

*(Sweep the cutoff down slowly.)* As the cutoff comes down, the high harmonics drop out and the sound gets darker.

*(Bring the cutoff back up and raise the resonance.)* Resonance gives the sound a nasal peak at the cutoff. On many filters, turning it up far enough makes the filter produce a tone of its own. This is called self-oscillation.

*(Show the other filter types.)* A lowpass removes high frequencies and is the most common type in synthesizers. A highpass removes low frequencies, so the sound gets thinner. A bandpass keeps a band around the cutoff and removes what is above and below it.

The slope, from 6 to 24 dB per octave, sets how quickly the level falls past the cutoff. At 24 dB per octave the harmonics past the cutoff drop away quickly, and at 6 they fade gradually.

---

## Slide 8: Pitch & Frequency
**~2 min**

Frequency is a measurement in cycles per second. Pitch is the musical name for what we hear, such as A4 or C3.

*(Sweep the frequency slider and play audio.)* A low frequency sounds like a low note, and a high frequency sounds like a high note.

*(Click notes on the keyboard.)* A4 is 440 Hz. A5, one octave up, is double that at 880 Hz. A3, one octave down, is half at 220 Hz.

Every octave doubles the frequency, so the distance in hertz between octaves grows as you go up. The 1 Volt per Octave slide shows how synths handle this.

---

## Slide 9: 1 Volt per Octave
**~2 min**

Modules also need a rule for turning voltage into pitch.

The most common standard is **1 volt per octave**. Each added volt doubles the frequency. The oscillator's tune knob sets the note at 0 volts, and from there +1V is one octave up and +2V is two.

*(Move the base note slider.)* Each semitone is a twelfth of a volt, or about 0.083 volts.

A keyboard, a sequencer and a random voltage source from three different makers can all drive the same oscillator, because they follow the same standard.

---

## Slide 10: Controlling Pitch
**~3 min**

Here are three ways to produce a pitch voltage.

*(Click keyboard keys.)* **Keyboard.** Each key sends its own voltage. Here C4 is 0 volts and C5 is 1 volt. The Minimoog worked this way.

*(Try the three sequencer patterns, then press Play.)* **Sequencer.** A sequencer loops a stored pattern and sends one pitch voltage per step. The buttons load a melody, a scale or an arpeggio. Click any cell to change a step.

*(Press Clock on the sample & hold, then Auto.)* **Sample & hold.** It takes a random voltage each time it receives a clock pulse, and holds it until the next one. The voltages fall anywhere in the octave, so most of them land between the notes of the scale.

*(Leave it running and press Quantize.)* The voltages are still random and the clock is the same. A quantizer moves each voltage to the nearest note of a chosen scale, which here is C major.

*(Point at the grid.)* The lines are the twelve semitones in the octave, and the labelled ones are C major. Each circle shows the voltage that was sampled, and the dashed line shows how far the quantizer moved it.

Both the sequencer and the sample & hold moved on a clock pulse. The Clocks slide, after Noise, covers those pulses.

---

## Slide 11: Noise
**~2 min**

Noise contains every frequency at once, at random, so it has no pitch.

*(Play white noise.)* White noise has equal energy at every frequency. It sounds like hiss, as on a radio between stations.

*(Switch to pink.)* Pink noise has less energy at high frequencies and sounds more like steady rain.

*(Switch to brown.)* Brown noise falls off faster still and sounds like a low rumble.

*(Sweep the filter cutoff.)* Filtering noise makes many sounds. A low cutoff gives rumble and wind, and a high cutoff gives hiss and spray. Hi-hats, snares and surf can all be made this way.

---

## Slide 12: Clocks
**~3 min**

A clock is a steady stream of pulses. A sequencer moves one step for each pulse, and a sample & hold takes one new value for each pulse.

*(Press Listen with only ×1 on.)* This clock sends one pulse per beat. At 120 beats per minute, dividing by 60 gives 2 beats per second, which is 2 Hz.

*(Move the tempo, then return it to 120.)* The tempo sets how often the pulses arrive.

A clock often runs faster than the beat. Patterns are usually written in sixteenth notes, so the clock driving a sequencer commonly sends four pulses per beat. At 120 BPM that is 8 Hz.

*(Turn on ÷2, then ÷4.)* A clock divider counts pulses. The ÷2 output sends one pulse for every two that arrive, and ÷4 sends one for every four. You could send ×1 to a hi-hat and ÷4 to a kick, and they stay in time because both come from the same clock.

*(Turn off ÷2 and turn on ÷3.)* Now ÷3 is running against ÷4. They land together on beat 1, separate, and land together again 12 beats later, because 12 is the smallest number that both 3 and 4 divide into. This is a polyrhythm.

Two sequencers on one clock can still be on different steps if one of them started late. A pulse into the **reset** input sends a sequencer or divider back to its first step. Sending one reset to all of them lines them up again.

If someone asks about swing, clock multipliers or MIDI clock, the Clocks chapter at signalfunctionset.com/synthesis/clocks covers swing, multipliers and MIDI clock's 24 pulses per beat.

A clock pulse marks when something starts. A note also needs to end, and the gate controls that.

---

## Slide 13: Gates & Triggers
**~2 min**

A **gate** is a voltage that stays high as long as you hold a key. When you press the key it goes to 5 volts, and when you let go it returns to zero.

*(Hold the Gate button and show the canvas.)* The sound plays for as long as the voltage is high.

A **trigger** is a short pulse that marks the start of an event. It has no information about how long the event lasts.

*(Tap Trigger repeatedly.)* Each tap makes a short burst.

A sustained note needs a gate. A drum hit usually needs only a trigger.

With only a gate, the sound switches on and off at once. A piano note starts quickly and then dies away over several seconds. An envelope produces that kind of change.

---

## Slide 14: Envelopes
**~3 min**

An envelope shapes how a value changes over the life of a note. An organ note stays at one level until you let go, and a piano note fades while you hold it. Those are two different envelopes.

This envelope has four stages.

**Attack** is the time it takes to rise from zero to its peak. A fast attack sounds like a pluck, and a slow one swells.

**Decay** is the time it takes to fall from the peak to the sustain level.

**Sustain** is the level it holds while the gate is high. The other three settings are times, and this one is a level.

**Release** is the time it takes to fall to zero after the gate goes low.

*(Adjust the sliders and trigger it.)* Short attack, short decay and no sustain make a pluck. Slow attack and high sustain make a pad.

*(Toggle A/D and ADSR.)* Some envelopes have only attack and decay, which works well for percussion.

The envelope puts out a control voltage. You hear it when it controls something else, such as the level of a sound.

---

## Slide 15: The VCA
**~2 min**

The VCA, or voltage-controlled amplifier, sets the level of a signal from a control voltage. It has two inputs, one for the signal and one for the control voltage, and it multiplies them together.

*(Show Manual mode and adjust the level.)* In manual mode the slider sets a fixed volume.

*(Switch to Envelope mode and trigger it.)* In envelope mode the envelope sets the volume. Each trigger makes the note rise, hold and fade in the shape of the envelope.

Without a VCA, the oscillator sounds continuously. With an envelope controlling a VCA, you get separate notes.

*(Adjust the level in envelope mode.)* The level slider sets a minimum volume, and the envelope adds to it.

Most patches use several VCAs, because any signal you want to control the level of needs one.

---

## Slide 16: The LFO
**~3 min**

An LFO is an oscillator that runs too slowly to hear as a pitch. We use it as a control signal.

*(Sine, moderate rate, pitch target, play.)* Sent to pitch, it makes **vibrato**.

*(Switch to the filter target.)* Sent to the filter cutoff, it makes a **wah** effect as the brightness goes up and down.

*(Switch to the amp target.)* Sent to volume, it makes **tremolo**.

*(Change the waveform to square.)* The LFO's shape changes the effect. A square wave on volume switches the sound on and off, and a triangle moves it up and down at an even rate.

*(Adjust rate and depth.)* Rate sets how fast it moves and depth sets how far. Slow and shallow settings give a gentle vibrato.

The LFO is the same in all three cases. The name of the effect comes from where you send it.

---

## Slide 17: Envelope as Modulation
**~2 min**

An LFO repeats continuously, and an envelope runs once per note.

*(Set the target to filter and trigger it.)* Sent to the filter, the envelope makes the brightness rise and fall with each note. With a short decay, the note starts bright and gets darker, which is a common sound in subtractive synthesis.

*(Switch to pitch.)* Sent to pitch, it bends the note. A short attack and fast decay sweep the pitch at the start of each note, which is how many synthesized toms are made.

*(Switch to amp.)* Sent to amplitude, it works the same way as on the VCA slide.

An envelope can control any setting that accepts a control voltage.

---

## Slide 18: Building the Classic Voice
**~3 min**

Moog released the Minimoog in 1970. Its signal path runs from the oscillators to a filter and then to an amplifier, with envelopes controlling the filter and the amplifier. A keyboard supplies the pitch and the gate. Many synthesizers since have used a version of this path.

In the Minimoog, this path is wired inside the instrument. On a modular synth you make each connection with a cable, so you can also change it.

If anyone asks about the Minimoog's envelopes: Moog called them contour generators, and they have attack, decay and sustain controls. A switch makes the release use the decay time.

Next we'll build the voice one block at a time.

---

## Slide 19: Build the Voice
**~6 min**

There are seven steps, and each adds one block.

*(Step 1, press Listen.)* **One oscillator into the output.** Switch waveforms while it plays. The pitch stays the same and the timbre changes, as on the Four Waveforms slide.

*(Step 2.)* **Add the filter.** The oscillator is playing the same note, and the filter has removed some of the high harmonics.

*(Step 3.)* **Add a pitch source.** This can be a keyboard, a sequencer or any other source that follows one volt per octave. The pitch changes on each step, but the sound never stops.

*(Step 4.)* **Add an envelope.**

*(Pause. Ask what changed.)*

The sound is the same as before. The envelope is running on every step, but its output isn't patched to anything.

*(Step 5.)* **Add the VCA**, with the envelope controlling it.

*(Let it play for a while.)*

You can now hear separate notes, because the envelope opens and closes the VCA on each step.

*(Step 6.)* **Add the LFO** to the filter cutoff, through an attenuator. The attenuator sets how much of the LFO reaches the filter.

*(Step 7.)* **Add a second envelope to the same cutoff.** The envelope makes the start of each note bright, and the LFO keeps moving the cutoff while the notes play.

This is the complete classic voice.

*(Switch to the rack.)*

---

## Slide 20: Next Steps
**~2 min** (the closing slide)

*(Leave this up while people pack away.)*

**Download VCV Rack.** The standard version is free, and it runs on macOS, Windows and Linux. Its library has versions of hardware by Befaco, Mutable Instruments, 4ms, ALM/Busy Circuits, Bastl and Erica Synths, and many are free. If you're thinking about buying a module, you can try it there first. My own modules are in the library under Signal Function Set.

**Join Synth Library.** Members can borrow hardware and take it home. The list currently includes a Moog Mother-32, an Instruo Seashell, a Korg Monologue, a Make Noise 0-Coast and several Pittsburgh Modular instruments.

**Keep reading.** My interactive guide, Introduction to Sound Synthesis, covers today's topics in more depth and goes on to sequencers, FM, sampling and effects. Welsh's Synthesizer Cookbook has patches for specific sounds. Allen Strange's Electronic Music covers the theory. Omri Cohen's cookbooks and YouTube channel cover VCV Rack.

The web addresses are on the slide.

---

# VCV Rack

Everyone opens the patch files from here on. The modules are laid out with **no cables**, because people learn patching by making the connections themselves. Each rack has a Notes module with the brief on it, so anyone who arrives late can read it.

## Getting oriented
**~5 min**

Cover three things before Exercise 1.

**Patch cables.** Drag from an output to an input to make a connection. Drag the cable off an input to remove it.

**Getting sound out.** The Audio module connects to your speakers or headphones. If you hear nothing, check its device selector before you check the patch.

**The scope.** Every exercise rack has one. Patch a signal into it when you want to see what the signal is doing.

---

## Exercise 1: Basic Voice
**~25 min** · `1 - Basic Voice.vcv`

Build the voice one cable at a time and listen after each one.

1. **VCO out to Audio.** Try each of the four waveform outputs.
2. **Insert the VCF.** Sweep the cutoff and listen to the high harmonics drop out. Then turn up the resonance and sweep it again.
3. **ADSR into the VCF cutoff CV.** The brightness now follows the envelope each time it receives a gate.
4. **VCA after the VCF, with the envelope into its CV.** Each note now has a beginning and an end.

*(Give people a minute at step 4.)*

The rack's Notes module asks: **how can you play this patch without a sequencer or a keyboard?**

Give them a minute before answering. One answer is to patch the LFO's square output into the ADSR gate, which triggers the envelope on every cycle. The LFO is then working as a clock.

Two tips while people work:

- **Use the Mult and the mixer.** VCV lets you stack cables on one output, but hardware needs a mult or a mixer to do the same job, so this is good practice.
- **Try any connection.** A wrong cable in VCV cannot damage anything. You can pull it out and try another input.

---

## Exercise 2: Pitch & Rhythm
**~25 min** · `2 - Pitch and Rhythm.vcv`

This rack has the same voice, plus a row of modules that control pitch and timing.

**MIDI to CV** connects a keyboard, or your computer keyboard if you don't have one. Patch its CV output to V/OCT and its gate output to the ADSR.

**SEQ-3** is an eight-step sequencer with three rows of pitch or CV, a gate for each step, and its own clock. Patch row one to V/OCT and the trigger output to the ADSR. Program a bass line, then turn some steps' gates off to make rests.

**One clock for the patch.** Patch the second LFO's square output to the SEQ-3 Clock input. SEQ-3 now moves one step per LFO cycle, and its own clock stops. Set the LFO to 2 Hz and the sequence runs at 120 steps per minute. Then patch the SEQ-3 Clock output to the Gate input on Process, so the sample & hold follows the same clock.

**A divided clock.** The SEQ-3 output for step 1 goes high once every eight steps, so it works as a ÷8 output. Patch it to anything you want to happen once per pass through the sequence.

**Random into Process.** Patch Random into the Process voltage input. The sample & hold output now gives a new random voltage on every clock pulse. Patch it to V/OCT in place of the sequencer.

**Quantizer.** Let people hear the random voltages first, then patch the Quantizer between Process and V/OCT and choose a scale. Take it out and put it back so they can compare.

---

## Exercise 3: Modulation & Variation
**~20 min** · `3 - Modulation and Variation.vcv`

This rack adds utility modules, which route and scale signals.

**Sequential switches (1 to 4 and 4 to 1)** send one signal to several destinations in turn, or choose between several sources in turn. They move on one position for each clock pulse.

**Mutes** turn signals off and on by hand, which is useful when you perform a patch.

**8VERT** attenuates and inverts signals. Spend extra time on this one, because most modulation needs to be reduced before it suits its destination. The small arrows show that each input is normaled to the next channel down, so one signal can feed several destinations at different amounts from a single cable.

**Noise** is on this rack. Filtered noise with a short envelope makes percussion, and noise into the sample & hold gives random voltages.

This rack and the Exercise 4 rack also contain Chorus, Flanger, Phaser and Reverb from VCV Pro, which is a paid product. On the free version of Rack those four modules may not load. The exercise does not use them.

---

## Exercise 4: Effects
**~15 min** · `4 - Effects.vcv`

The rack has delay, chorus, flanger, phaser and reverb. Only the delay is in the free version of Rack. For a free reverb, add Plateau by Valley from the library before the workshop.

Let people experiment. If the group wants a task, patch the VCA output into the delay, raise the feedback until the repeats stop fading, and then modulate the delay time with an LFO.

---

## Breaking the paradigm
**~30 min** · stay on the Exercise 3 or 4 rack

Add a second VCO from the module browser first. The FM patch needs it.

**Breaking pitch.** Patch an LFO into V/OCT. A slow LFO makes vibrato, and a faster one sounds like a siren. At audio rate you stop hearing the pitch move and hear a change in timbre, which is frequency modulation, or FM. Then patch noise through the sample & hold into V/OCT for random pitches.

**Breaking timbre.** Patch the second VCO into the first one's FM input. This adds frequencies that were not in the original waveform, which a lowpass filter cannot do. Next, patch an audio-rate signal into the VCF cutoff CV. Then turn the resonance up until the filter self-oscillates, unplug the oscillator, and patch the sequencer into the filter cutoff.

**Breaking rhythm.** Unplug the SEQ-3 Clock input so it runs on its own clock, and turn up its Tempo CV knob. Patch a slow random voltage into the Tempo input, and the tempo drifts. Then patch one of SEQ-3's own CV rows into the Tempo input, so each step's value sets how long that step lasts. The Clock input will not work for this, because it moves one step per pulse and ignores how high the voltage is. Finally, send the same gate to two envelopes with different shapes, one for the filter and one for the amplitude.

*(Stop wherever you are when time runs out.)*

---

## If there's time

`5 - Designers.vcv` has third-party modules with a note on each maker: 4ms, Audible Instruments (VCV's versions of the Mutable Instruments modules, under different names), Befaco, Valley, Vult, and my own Signal Function Set. People need these plugins installed to open it.

`6 - Connecting to Hardware.vcv` is the only file that is already patched. It shows Befaco's MIDI Thing V2 and a 16-channel audio interface, for anyone who wants to connect VCV to hardware.
