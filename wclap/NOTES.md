# ZL Limiter

A WCLAP port of [ZL Limiter](https://github.com/ZL-Audio/ZLLimiter) by zsliu98 (AGPL-3.0, release 0.1.0, which its README calls
work in progress). It is not an official build.

Build: `scripts/build-port.sh ../zl-limiter` in `circuit-forge`. It needs the submodule `highway`, not `JUCE`.

## What works

Tried by script in the kit's test page, in Chromium, WebKit and Firefox:

- all knobs, menus and buttons, the curves, the meters and the measured values with their histogram
- presets: saving, groups, importing, loading, also after reopening
- the settings with colours, and the size, also after reopening
- loading a state with the editor open, and editing, loading a state and reopening while the host runs no audio

The sound of the unchanged original with its own JUCE and of these sources with the kit's JUCE is identical to the bit in 515 renders:
all oversampling rates, dithers and true peak settings, mono and stereo, blocks from 37 to 2048 samples, and parameters that change.
`module.wasm` differs from the original on ARM by up to 0.00006, one step of the 16 bit dither, because WebAssembly has no fused
multiply-add. Against the original built without it, 85 of 91 renders of 30 s are identical and the rest differ by less than 1e-42.
The reported latency is the measured one at every oversampling rate.

## What doesn't

- As in the original, true peaks can pass the ceiling with "TP" on: with noisy test signals by up to 0.6 dB without oversampling and 0.3 dB
  with it. The samples themselves stay below, except for the dither, which is added after the limiter.
- As in the original, a new input gain with "Linked" glides for a quarter of a second. With a loud input the output passed the ceiling for
  the first half second meanwhile, by up to 20 dB in a test that loaded such a state while playing.
- The original keeps settings and presets in files for all its instances. Here they are kept as long as the plugin is loaded, and
  beyond that only if the host gives the plugin a folder. A setting changed less than a second before the editor closes may be lost.
- The folder button of the presets imports files, as there is no folder to show. The folder button of the settings does nothing.
- Names of presets show gaps for characters outside of the fonts: these have Latin letters, but of Chinese and Japanese only the
  characters in the tooltips. The names themselves are kept.
- While the host runs no audio, a new latency (oversampling) is reported with the next block, as in the original.

Not tested: the page in a native host, long sessions, touch.

## What was changed

- `PluginProcessor`: no editor with `ZLLIMITER_HEADLESS`. `module.wasm` plays and has no editor, `ui.wasm` holds a second processor
  that is only edited and shown. `setValueMeasurementActive()` tells it whether the transport runs.
- `controller.hpp`: `restartAnalyzer()` gives the second processor's analyser the format of the engine.
- `limiter_attach.cpp`: values that aren't finite, from a damaged state, are ignored. A ceiling that isn't a number put such samples
  into the output in WebAssembly, unlike on ARM.
- `worker_thread.hpp`, `curve_panel`: the thread that calculates the curves runs from the message loop with `ZLLIMITER_NO_THREADS`.
- `logo_panel.cpp`: the name in place of the logos with `ZLLIMITER_TEXT_LOGO`.
- `preset_browser`: importing files with `ZLLIMITER_IMPORT_PRESETS`. Presets and groups whose names start with `~` were written outside
  of the presets' folder.
- `compact_combobox`, `item_tooltip.hpp`: tooltips of menu items without the author's changes to JUCE.

## Licences

- The logos of ZL Audio and of ZL Limiter aren't covered by the AGPL, says the README. They are left out.
- Inter is under the OFL. Its subset is ASCII only: the translated tooltips use a subset of Noto Sans SC (OFL).
- The README credits Material Symbols (Apache-2.0) without saying for which icons.
- The dither follows xoshiro256** (Blackman and Vigna) and the ATH A curve of SSRC (Naoki Shibata, Boost Software License).
