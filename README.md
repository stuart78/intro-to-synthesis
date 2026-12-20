# Intro to Synthesis

An introductory synthesis workshop, written and taught by Stuart Frederich-Smith at [Synth Library Portland](https://www.synthlibraryportland.org).

Two hours, no prior experience assumed. It starts with what a voltage is. By the end, everyone has patched a complete subtractive voice and then re-patched it in other ways. This repo has the slides, speaker notes, outline and patches I use to run it.

Run at Synth Library Portland on **29 March 2026** and **16 August 2026**.

## The deck

`intro-to-synthesis-slides.html` is the whole presentation. It has twenty slides in one HTML file, with no build step and no dependencies.

Nearly every slide makes sound. The title slide is a playable mini synth with two oscillators, a crossfader, a filter and a working oscilloscope. Later slides have a clickable keyboard, a step sequencer, a sample and hold with a quantizer, a clock with dividers, and filter controls that redraw the spectrum as you drag. A seven-step builder assembles the classic voice one block at a time so you can hear what each block adds.

Open it in any modern browser, from disk or from a static server. Each slide has its own URL:

```
intro-to-synthesis-slides.html#slide-6
```

Refreshing the page keeps your place, and you can link directly to a slide.

**Use a wired output if you are presenting.** Bluetooth adds 150 to 300ms of latency, which is enough to make the sequencer playhead look a step ahead of the sound.

## Running the workshop

| File | What it is |
| --- | --- |
| `talk-track.md` | Speaker notes, one section per slide, then the VCV Rack walkthrough |
| `intro-to-synthesis-outline.md` | Slide inventory, running times, and the hands-on exercise sequence |
| `Patches/` | Six VCV Rack racks for the hands-on half |
| `Web Export/` | Deploy copy of the deck |
| `signalfunctionset-page.md` | A copy of the workshop page on [signalfunctionset.com](https://signalfunctionset.com/projects/intro-to-synthesis/) |

The outline includes a two-hour cut and a two-session version, because the full material takes about 2 hours 45 minutes.

## The patches

The hands-on half uses [VCV Rack](https://vcvrack.com). The standard version is free and runs on macOS, Windows and Linux. The six racks in `Patches/` build on each other:

1. **Basic Voice**: oscillator, filter, envelope, VCA
2. **Pitch and Rhythm**: keyboard, sequencer, sample and hold, quantizer
3. **Modulation and Variation**: switches, mutes, attenuverters, noise
4. **Effects**: delay, chorus, flanger, phaser, reverb
5. **Designers**: a tour of third-party modules
6. **Connecting to Hardware**: MIDI and audio interfaces

The first four have the modules laid out and **no cables**, because people learn patching by making the connections themselves. Each of those racks has a Notes module with the brief written on it.

The racks for exercises 3 and 4 include Chorus, Flanger, Phaser and Reverb from VCV Pro, which is paid, so those four modules may not load in the free version. The Designers rack uses third-party plugins that you add from the VCV Library.

## License

[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/), with one
deliberate exception: **you may teach workshops from this material, including
ones you charge for.** Credit me, do not sell the material itself, and otherwise
help yourself. See [LICENSE.md](LICENSE.md) for the detail, including the two
images that are not mine to license.

## Author

Stuart Frederich-Smith. I design Eurorack and VCV Rack modules as [Signal Function Set](https://signalfunctionset.com).

Thanks to [Synth Library Portland](https://www.synthlibraryportland.org) for hosting.
