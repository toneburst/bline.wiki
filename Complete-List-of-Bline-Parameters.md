## Bline Global

- **Position X**: X Coordinate on the Pattern Map. 1.0 - 5.0 range
- **Position Y**: Y Coordinate on the Pattern Map. 1.0 - 5.0 range
- **XY Jitter**: Master level for per-step random coordinate offset. 0.0 to 1.0 range
- **Swap Channels**: Offset pattern data lookup indices of channels. With a setting of 1, channel 1 (note) reads data from channel 2 (octave) of the pattern data table. Indices *wrap* so that channel 6 will lookup pattern data from pattern channel 1 in the data table. 0 to 5 range
- **Gate Length**: Gate-length of generates notes. 0.1 to 0.9 of 16th-note step
- **Loop Length**: All pattern channels are reset to step 1 after this period.
     1. 1/2 Bar
     1. 1 Bar
     1. 2 Bars
     1. 4 Bars
     1. 8 Bars
     1. 16 Bars
- **Master Offset**: Step-offset. Shift start-point of all pattern channels. Range 0 to 15 steps
- **Clock Swing**: Swing. 0.0 to 100.0% 
 
## Bline Note

## Bline Octave

## Bline Accent

## Bline Slide

## Bline Rest

## Bline Quantiser

## Bline Output