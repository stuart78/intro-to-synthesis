---
title: Intro to Synthesis
description: "Intro to Synthesis is an interactive workshop on the fundamentals of subtractive synthesis. We build a classic synthesizer voice in VCV Rack from oscillator to VCA and then take it apart, and nearly every slide has a live Web Audio example."
date: 2026-03-29
learn: [the-classic-voice, build-the-voice]
updated: 2026-10-13
tags: [eurorack, workshop]
image: /images/intro-to-synthesis.jpg
imageAlt: "Intro to Synthesis workshop title slide: Synth Library Portland header logo on a teal background"
category: workshops
subhead: "An interactive introduction to subtractive synthesis"
---

A hands-on workshop at [Synth Library Portland](https://www.synthlibraryportland.org) on the fundamentals of subtractive synthesis. We start from nothing, build a classic synthesizer voice in [VCV Rack](https://vcvrack.com/), then take it apart.

Nearly every slide has a live Web Audio example, including a keyboard you can click, a sequencer whose steps you set by clicking, filter sweeps that redraw the spectrum as you drag, and envelopes you can hold and release, so each idea can be heard as soon as it is introduced.

The material from this workshop now has a longer written form in [Introduction to Sound Synthesis](/synthesis/), an interactive guide on this site that starts from the same subtractive voice and continues through FM, wavetables, sampling, sequencers and effects. The deck below is the shorter version, paced for a single workshop session.

<a href="/intro-to-synthesis/" class="slideshow-button">Start Slideshow</a> <span style="color:rgba(0,0,0,0.45);font-size:0.85rem;margin-left:0.5rem;position:relative;top:-2px">Looks best at 16:9</span>

## What we covered

The workshop sorts the parts of a synthesizer by three questions about a sound: what it sounds like (timbre), what note it plays (pitch), and when it happens (rhythm). On a modular synthesizer, control voltages and audio signals are both voltages and differ mainly in how fast they change, which is why most outputs can be patched into most inputs.

The timbre section covers the oscillator and the filter. It goes through the four basic waveforms, shows how adding overtones to a sine wave builds up a sawtooth, and then introduces the filter's cutoff, resonance and slope. Subtractive synthesis starts from a waveform that contains many harmonics and uses a filter to remove some of them, so the patches in the workshop start bright and get darker as the filter closes.

The pitch section covers frequency and the octave and the 1V/oct standard used on modular hardware, then compares three ways to drive pitch: a keyboard, a sequencer and a sample and hold. It finishes with noise, which has no pitch because it contains every frequency at once. The last section, on rhythm and dynamics, covers clocks, gates and triggers, ADSR envelopes, the VCA and the LFO. An LFO sent to pitch produces vibrato, sent to the filter cutoff it produces a wah effect, and sent to amplitude it produces tremolo.

## Building the voice

We then build the voice in seven steps, with audio at every stage: oscillator, filter, pitch source, envelope, VCA, LFO, and a second envelope on the cutoff. This is the signal path Moog used in the Minimoog in 1970, and most synthesizers since have used a variation of it.

I most enjoy teaching step four. You add the envelope and the sound does not change, because the envelope produces a control signal and nothing is using it yet. In step five the VCA arrives, the envelope opens and closes it, and the drone of the first four steps becomes separate notes. That is usually the point where people understand what a VCA is for. The patch files have the modules laid out and no cables connected, because people learn patching by making the connections themselves rather than by watching me make them.

## Breaking it apart

The last part of the workshop rewires the classic voice. The LFO is sped up past audio rate and patched into the filter, the pitch source is replaced with an envelope, and the sequencer is clocked from its own output. The modules stay the same throughout, and only the cables change.

## Materials and next steps

For more on how a waveform's shape sets its timbre, the interactive [How wavetables work](https://wavestack.app/learn/how-wavetables-work/) guide continues from where the oscillator section stops, and [The Harmonic Series](/guides/harmonic-series/) covers overtones in depth.

VCV Rack is free, and Befaco, Mutable Instruments, 4ms, ALM, Bastl, and Erica Synths all publish modules to its library, so you can try one before buying hardware. For further reading, I suggest *Welsh's Synthesizer Cookbook* by Fred Welsh, *Electronic Music: Systems, Techniques, and Controls* by the composer Allen Strange, and the VCV Rack tutorials by the composer and educator Omri Cohen.

- **[Interactive slide deck](/intro-to-synthesis/)**: the deck is a single file that runs in any modern browser and works offline. The source is on [GitHub](https://github.com/stuart78/intro-to-synthesis).
- **VCV Rack patches**: six starting racks in the [repo](https://github.com/stuart78/intro-to-synthesis) under `/Patches`, with no cables connected and each exercise's brief written on a Notes module inside the rack.

Thanks to [Synth Library Portland](https://www.synthlibraryportland.org) for hosting.
