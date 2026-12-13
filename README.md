<h1 align="center">Cockos Js Plugins - Lightweight DSP Plugin Suite for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-ff8c00?style=flat" alt="Release 2026"></p>

<p align="center"><i>Cockos Js Plugins - JSFX effects, MIDI utilities, channel tools, editable scripts</i></p>

<p align="center"><img src="./assets/cover.png" alt="Cockos Js Plugins on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ Install in One Click</h2>
​
<p align="center">
  <a href="https://emwilson1.github.io/cockos-js-plugins/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Cockos Js Plugins

Cockos Js Plugins is a lightweight DSP plugin suite bundled with REAPER, covering JSFX audio effects, MIDI utilities, and channel tools. Scripts are plain text and editable directly, so users can inspect or modify processing behavior without a compiler.
​
## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU or network | Any DirectX 9 compatible GPU | Dedicated GPU, no network needed |
| Storage | 200 MB free space | 1 GB free space for projects and presets |
| Product-specific | REAPER installed | REAPER 7.x with JSFX source folder writable |

## Recipes

### Recipe 1: Add a JSFX effect to a track

Insert a stock JSFX processor on an existing track and confirm it is active.

1. Select the target track in the REAPER track control panel.
2. Click the FX button to open the FX chain window.
3. Click Add, expand the JS category, and pick an effect such as `LOSER/3BandEQ`.
4. Enable the plugin checkbox and adjust sliders while playing audio.

**Gotcha:** JSFX plugins appear under the JS folder only after REAPER scans the Effects directory, so restart REAPER if a new script does not show up.

### Recipe 2: Edit a JSFX script in place

Modify the source of a bundled JSFX effect and hear the change immediately.

1. In the FX chain, click the Edit button on the JSFX plugin to open the script in the built-in editor.
2. Change a parameter, for example a gain multiplier or filter coefficient.
3. Press Ctrl+S to save, then click the Recompile button if changes are not applied automatically.
4. Click Close and compare the new sound against the original.

**Gotcha:** Saving a stock script overwrites the bundled copy, so duplicate the file first if you want to keep the default version.

### Recipe 3: Import a third-party JSFX file

Load a JSFX script downloaded from a forum or repository into REAPER.

1. Open Options, then Show REAPER resource path in Explorer.
2. Navigate to the Effects folder and create a subfolder for the new plugin.
3. Copy the `.jsfx` file into that subfolder.
4. In REAPER, click FX, then Add, and rescan or restart to refresh the list.

**Gotcha:** JSFX files with mismatched line endings or a BOM header may fail to compile, so save as UTF-8 without BOM if the plugin shows an error.

### Recipe 4: Route MIDI through a MIDI utility JSFX

Use a MIDI JSFX to transpose or filter incoming notes before they reach an instrument.

1. Add `MIDI/midi_transpose` or a similar MIDI JSFX to the track FX chain.
2. Place it before the virtual instrument in the chain order.
3. Set the transpose semitone value and the note range limits.
4. Play the MIDI keyboard and confirm the notes shift as expected.

**Gotcha:** MIDI JSFX must sit before the instrument in the chain, otherwise the instrument receives untransformed notes.

### Recipe 5: Chain channel tools for gain staging

Use channel tool JSFX plugins to trim, meter, and balance a signal path.

1. Insert a `Utility/volume` JSFX at the start of the FX chain for input trim.
2. Add a metering JSFX such as `Utility/analysis` after it to watch levels.
3. Add a channel tool at the end for pan or phase adjustment.
4. Set the trim so peaks stay below 0 dBFS on the meter.

**Gotcha:** Multiple gain stages can sum into clipping even when each plugin looks safe, so check the final meter after the last plugin.
​
### Recipe 6: Save a JSFX preset for reuse

Store your tuned JSFX settings as a preset and recall them on another track.

1. Open the JSFX plugin window and adjust parameters to taste.
2. Click the preset dropdown, then Save preset.
3. Enter a name and confirm the preset appears in the list.
4. On another track, load the same plugin and select the saved preset.

**Gotcha:** Presets are stored per user and per plugin file, so renaming the JSFX file can orphan its saved presets.

## FAQ

### Can I use Cockos Js Plugins outside REAPER?
​
JSFX plugins are designed to run inside REAPER. Other hosts generally cannot load JSFX scripts directly, and separate wrappers are required for non-REAPER use.

### Where are JSFX files stored on Windows?

They live in the REAPER resource path under the Effects folder, typically inside the user AppData directory. The exact location is shown via Options, then Show REAPER resource path.

### Do I need to compile JSFX scripts before use?

No. JSFX is interpreted at load time, so saving a text script and recompiling inside REAPER is enough. No separate compiler or build step is needed.

### Can I break a stock JSFX plugin by editing it?

Yes. Overwriting a bundled script changes its behavior for every project. Back up the original file or copy it to a new name before editing.

## Notes

Cockos and REAPER are trademarks of Cockos Incorporated. JSFX plugin names, folder paths, and bundled scripts referenced here reflect the standard REAPER distribution and may change between releases.

<!-- m:c7dea123ba -->
