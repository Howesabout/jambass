# Jambass

A squelchy mono bass synth with a 16-step acid sequencer. It runs in Chrome (or any modern browser) using the Web Audio API. Everything is one file, `index.html`, with no samples or build step. It's a sister project to [Jamotron](https://github.com/Howesabout/jamotron), [Jamogan](https://github.com/Howesabout/jamogan) and [Jammond](https://github.com/Howesabout/jammond).

Open `index.html` in Chrome, press **Play**, and twist the filter.

## Features

- One voice: a saw or square oscillator plus a sub-octave square, through a steep resonant low-pass filter, drive and a VCA
- A filter envelope that sweeps down from above the cutoff on every new note; accents make notes louder, brighter and snappier
- A 16-step sequencer: click the grid to place notes (an octave and a note per step), with octave up/down, accent and slide rows. A slide holds the note into the next one and glides between them.
- Patterns: Squelch, Rolling and Slow burn, plus Random (a fresh minor-pentatonic acid line) and Clear
- Key transpose (C1–C3) and tempo (60–200 BPM) with swing
- 12 knobs: cutoff, resonance, env mod, decay, accent, glide, sub osc, drive, delay (a dotted-eighth echo), volume, tempo and swing. Drag, scroll or use the arrow keys; double-click resets.
- A two-octave keyboard (C1–C3) you play live: mono with last-note priority, gliding when you hold one key and press another
- Mouse and multi-touch, computer keyboard (`A`–`'` white keys, `W E T Y U O P` black keys, `Z`/`X` octave, `Space` play/stop), and Web MIDI: hard hits are accented, CC 74 is cutoff and CC 71 resonance
- Silent until you play: there is no background hum or noise
- Your pattern, key and knob settings are kept between visits
