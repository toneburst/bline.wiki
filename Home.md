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

The basic concept underpinning Bline (and borrowed from Anushri/Grid) is that of a matrix of "pattern nodes". Nodes are arranged in a notional 2-dimensional 5x5 grid. Think of it like a map - a pattern map.

Each of the 25 nodes consists of a 16-step note pattern.

Parameters are provided to set the coordinates of an imaginary point on the map.

At each sequencer step, the script looks up the values for the current step in the 4 pattern nodes around the selected coordinates.

It then blends these values based on the distance to each of the nodes.

The result is a continuous, navigable "pattern space", where patterns  morph smoothly in 2 dimensions.

## Pattern Channels

In the original MI implementation, each pattern node consists of 4 "channels", each consisting of 32 steps -

1. Bass drum
1. Snare drum
1. High-hat
1. Accent

## Bline Channel Types


