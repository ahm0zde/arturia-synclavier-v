<h1 align="center">Arturia Synclavier V - Additive and FM Synthesizer on Windows 10/11</h1>

<p align="center"><i>Arturia Synclavier V recreates the landmark digital synthesizer as a software instrument for modern DAWs. It is built for sound designers, composers, and film scorers who want harmonic editing, resynthesis, and time slicing in one plugin.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-f59e0b?style=flat&labelColor=555" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Arturia Synclavier V on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://ahm0zde.github.io/arturia-synclavier-v/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Arturia Synclavier V

Arturia Synclavier V is a software synthesizer plugin from Arturia that models the original Synclavier digital instrument, combining additive synthesis and FM in a single sound engine. Unlike subtractive synths that start from a filter and oscillator, it lets you shape individual harmonics and resynthesize sampled material, which gives it a distinct tonal character.

The plugin was built for music production and scoring work on Windows, where it runs inside a DAW as a VST3 or standalone instrument. It loads and saves its own preset format, imports samples for resynthesis, and sits alongside your other virtual instruments in the plugin browser so you can layer it with orchestral libraries, drums, or hybrid textures.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core i5 or AMD equivalent | Intel Core i7 or AMD Ryzen 7 |
| RAM | 8 GB | 16 GB or more |
| GPU or network | No dedicated GPU required | No dedicated GPU required |
| Storage | 2 GB free for plugin and presets | 10 GB free for sample libraries |
| Host | VST3 or standalone support | VST3 host with sidechain and MIDI routing |

## What It Does

* Generates tones through additive synthesis by mixing up to 24 partials per voice.
* Applies FM modulation between operators to produce metallic, bell-like, and evolving timbres.
* Resynthesizes imported audio samples into editable harmonic spectra.
* Slices samples across time so different harmonic snapshots play in sequence.
* Edits individual harmonics in a graphical display for precise spectral shaping.
* Plays up to 24 voices simultaneously with per-voice envelopes and modulation.
* Saves and recalls full patches, including harmonic tables and sample mappings, as presets.

## Why It's Useful

When you need a sound that sits between an acoustic instrument and pure synthesis, additive resynthesis gets you there faster than stacking effects on a sampler. You can load a recording of a struck bell or a breathy flute, resynthesize it, and then bend its harmonics into something that no physical instrument could produce. That process is slow to fake with other tools and nearly impossible to do by ear alone.

Film and game scoring often calls for textures that evolve over time rather than repeat. Time slicing lets you take a single sample and spread its harmonic content across a phrase, so a sustained note can shift character as it holds. Composers use this to match a cue to picture without reaching for a dozen layered patches.

The harmonic editor also helps when a preset is close but not right. Instead of scrolling through filters and EQ, you drag individual partials until the timbre lands where you want it. That directness saves time during a session when the clock is running and the director is waiting.

## Getting Started

1. Run the Arturia installer, choose the VST3 destination that matches your DAW's plugin folder, and finish the setup.
2. Open your DAW, rescan plugins, and insert Synclavier V on a new instrument track.
3. In the plugin, open the preset browser and load a factory patch to confirm audio is flowing.
4. Click the Timbre tab and drag one harmonic slider to hear the tone change in real time.
5. Save your edited patch with the Save button in the toolbar so it appears in your user presets.

## Common Tasks

**Resynthesize a sample.** Open the Resynthesis panel, click Load Sample, and pick a WAV file from your library. Adjust the analysis window until the harmonic display looks clean, then Apply to map the spectrum to the current voice.

**Slice a sample over time.** In the Time Slice view, set the number of slices and press Analyze. Drag slice markers to align with transients, then play the keyboard to hear each slice mapped across the range.

**Edit harmonics by hand.** Open the Timbre editor, select the partial you want, and drag its level slider. Use the Draw tool to paint a shape across several partials at once for broad spectral moves.

**Save a custom preset.** Click Save As in the toolbar, name the patch, and pick a user bank. The preset stores harmonic tables and any loaded samples so it reloads exactly as you left it.

## FAQ

### Can Synclavier V import my own samples?

Yes. The Resynthesis panel accepts WAV and AIFF files, analyzes them into harmonic data, and maps the result onto the current voice for further editing.

### Does it work as a standalone app or only inside a DAW?

Arturia ships both a VST3 plugin and a standalone version, so you can play it without opening a host if you just want to audition patches.

### How many voices can play at once?

The engine supports 24-voice polyphony, which is enough for chords and layered parts without audible voice stealing in most arrangements.

### Can I use my own wavetables or harmonic tables?

You can build harmonic tables from scratch in the Timbre editor or derive them from resynthesized samples, then save them as part of a preset for reuse.

## Notes

Synclavier is a trademark of its respective owner. Arturia Synclavier V is an Arturia product, and this page is an independent description of the Windows plugin. Feature availability may change with Arturia updates.