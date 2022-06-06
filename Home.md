## Overview

Bline is an acid-style parametric bassline sculptor inspired by the "Topographic Drum Sequencer" concept developed by Mutable Instruments and initially used in their [Anushri](https://mutable-instruments.net/archive/anushri/manual/) DIY synthesiser, later forming the basis of their [Grids](https://mutable-instruments.net/modules/grids/) Eurorack-format module.

It takes the form of a Lua script for the [Norns](https://monome.org/norns/) Sound Computer platform by Monome, and will run on an original Norns, the DIY Norns Shield or Fates hardware.

Bline creates bassline patterns which can be played by standalone hardware or virtual-instrument Roland TB-303 emulators via MIDI.

Patterns are created in realtime based on values looked up from a hard-coded dictionary of random values. A number of parameters are provided to shape and transform the resulting patterns.

When developing the script, I wanted to following

- Generated patterns should not be random! The same parameter values should always produce the same patterns
- Small changes to parameters will produce small changes in the resulting pattern, larger parameter changes will produce more extreme changes in output

## The Topographic Sequencer Concept 


