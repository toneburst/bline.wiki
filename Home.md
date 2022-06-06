## Overview

Bline is an acid-style parametric bassline sculptor inspired by the "Topographic Drum Sequencer" concept developed by Mutable Instruments and initially used in their [Anushri](https://mutable-instruments.net/archive/anushri/manual/) DIY synthesiser, later forming the basis of their [Grids](https://mutable-instruments.net/modules/grids/) Eurorack-format module.

It takes the form of a Lua script for the [Norns](https://monome.org/norns/) Sound Computer platform by Monome, and will run on an original Norns, the DIY Norns Shield or Fates hardware.

Bline creates bassline patterns which can be played by standalone hardware or virtual-instrument Roland TB-303 emulators via MIDI.

Patterns are created in realtime based on values looked up from a hard-coded dictionary of random values. A number of parameters are provided to shape and transform the resulting patterns.

In developing the script, I was working towards fulfilling the following requirements:

- Generated patterns should not be random! The same parameter values should always produce the same patterns
- Small changes to parameters should produce small changes in the resulting pattern, larger parameter changes should produce more extreme changes in output
- Parameters should be easy to understand, and easily "performable"
- The most important parameters of the script should be exposed in a simple user interface on the Norns display

## The Topographic Sequencer Concept 


