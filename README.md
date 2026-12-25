# Slopewave

A modular synthesizer that runs in a web page. Patch 23 modules together, watch their voltages move, and play the result from the screen, a computer keyboard or a MIDI keyboard.

It is inspired by the Serge Modular system. It recreates what the modules do, not the electronics inside them, so patches work the same way but it will not sound identical to the hardware.

## Run it

Open `index.html` in a browser and press **Start**. There is nothing to install or build. MIDI needs a browser that supports Web MIDI, such as Chrome.

To host it on GitHub Pages, push these files to a repository, then choose the branch under **Settings > Pages**.

## Learn it

Press **Tutorials** at the top of the page. Nine guided lessons start from an empty rack, show only the modules they need, and light up each jack and knob in turn:

1. Make your first sound
2. Play it from the keyboard
3. Notes below the note
4. Random notes that play themselves
5. A sequence with a filter
6. See what you hear
7. Bells and metal
8. One line, three voices
9. Patches that decide

## Patch it

- Each patch opens with only the modules it uses. Tap **+ Module** to add one, or the × on a panel to take it off. With a mouse, drag modules where you want them.
- Tap an output, then an input. With a mouse you can also drag.
- Tap a connected input to pull its cable out, then Cancel or Esc to drop it.
- Patch a slope's **End** to its own **Trig** and it cycles. Make it fast and it is an oscillator.
- Drag knobs up and down. Hold Shift for fine moves and double-tap to reset.
- Computer keys A to L play notes.

## What is inside

- **Sources:** two oscillators, white and pink noise, a random sawtooth for sampling
- **Control:** four slope generators, an ADSR, a 16 x 4 touch sequencer, a smooth and stepped generator, a shift register
- **Sound shaping:** three wave shapers, a ring modulator, a variable Q filter, a ten-band resonant EQ, a mixer with VCAs
- **Utilities:** two comparators, two processors, an oscilloscope

It comes with 26 starter patches and an empty rack. You can save patches in the browser, export them as JSON, and render any patch to WAV. The same patch and seed always give the same result.

## How it works

Everything is in `index.html`. The whole patch runs inside one AudioWorklet at twice the output sample rate, and every cable delays its signal by one internal sample. That is what lets feedback patches work. The page loads the Jost typeface from Google Fonts and falls back to a system font offline.

## Credits

Inspired by the Serge Modular system created by Serge Tcherepnin. This is an independent project, not affiliated with or endorsed by him or by the makers of Serge modules.

Some starter patches are adapted from:

- *An Introduction to the Serge Modular Music System* by Rich Gold with Darrel Johansen and Marina LaPalma
- The [Serge Patch Quick Reference](https://docs.google.com/spreadsheets/d/1lvZ-wDBn_yVEThCjtVBJgLzp6FQL1t48hXWPaoStrHg/) spreadsheet

## Licence

MIT. See [LICENSE](LICENSE).
