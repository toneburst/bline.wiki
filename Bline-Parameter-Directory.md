Bline parameters are divided into groups. Below is a complete list of all parameters and their purpose.

## Bline Global. 

Global Bline pattern parameters.

- **Position X**: X Coordinate on the Pattern Map. 1.0 - 5.0 range
- **Position Y**: Y Coordinate on the Pattern Map. 1.0 - 5.0 range
- **XY Jitter**: Master level for per-step random coordinate offset. 0.0 to 1.0 range
- **Swap Channels**: Offset pattern data lookup indices of channels. With a setting of 1, channel 1 (note) reads data from channel 2 (octave) of the pattern data table. Indices *wrap* so that channel 6 will lookup pattern data from pattern channel 1 in the data table. Basically 6 variations on the pattern-map. 0 to 5 range
- **Gate Length**: Gate-length of generates notes. 0.1 to 0.9 of 16th-note step
- **Loop Length**: All pattern channels are reset to step 1 after this period.
     + 1/2 Bar
     + 1 Bar
     + 2 Bars
     + 4 Bars
     + 8 Bars
     + 16 Bars
- **Master Offset**: Step-offset. Shift start-point of all pattern channels. Range 0 to 15 steps
- **Clock Swing**: Swing. 0.0 to 100.0% 
 
## Bline Note

Bline *note*-channel parameters.

- **Note Length**: Number of steps of channel pattern to play. Playback position *wraps*, so if set to eg 13, the first 13 steps of the pattern will play, and step 1 will play at the next clock pulse. Pattern will also be reset to step 1 after the period set with the Global *Loop Length* parameter. Range 1 to 16
- **Note Offset**: Offset channel playback position. Range 0 to 15 steps
- **Note Jitter Scale**: Per-step random pattern-map coordinate offset scale. Allows the global *XY Jitter* offset amount to be scaled per-channel. Range 0.0 to 1.0
- **Note Freeze Position**: Freeze XY Position for this channel. Per-channel *Length*, *Offset* and *Jitter Scale* still settings are still applied. ON/OFF

## Bline Octave

Bline *Octave*-channel parameters.

- **Octave Length**: Number of steps of channel pattern to play. Playback position *wraps*, so if set to eg 13, the first 13 steps of the pattern will play, and step 1 will play at the next clock pulse. Pattern will also be reset to step 1 after the period set with the Global *Loop Length* parameter. Range 1 to 16
- **Octave Offset**: Offset channel playback position. Range 0 to 15 steps
- **Octave Jitter Scale**: Per-step random pattern-map coordinate offset scale. Allows the global *XY Jitter* offset amount to be scaled per-channel. Range 0.0 to 1.0
- **Octave Freeze Position**: Freeze XY Position for this channel. Per-channel *Length*, *Offset* and *Jitter Scale* still settings are still applied. ON/OFF

## Bline Accent

Bline *Accent*-channel parameters.

- **Accent Density**: Density of Accent triggers output. Range 0.0 (no triggers) to 1.0 (trigger on every step)
- **Accent Length**: Number of steps of channel pattern to play. Playback position *wraps*, so if set to eg 13, the first 13 steps of the pattern will play, and step 1 will play at the next clock pulse. Pattern will also be reset to step 1 after the period set with the Global *Loop Length* parameter. Range 1 to 16
- **Accent Offset**: Offset channel playback position. Range 0 to 15 steps
- **Accent Jitter Scale**: Per-step random pattern-map coordinate offset scale. Allows the global *XY Jitter* offset amount to be scaled per-channel. Range 0.0 to 1.0
- **Accent Freeze Position**: Freeze XY Position for this channel. Per-channel *Length*, *Offset* and *Jitter Scale* still settings are still applied. ON/OFF

## Bline Slide

Bline *Slide*-channel parameters.

- **Slide Density**: Density of Slide triggers output. Range 0.0 (no triggers) to 1.0 (trigger on every step)
- **Slide Length**: Number of steps of channel pattern to play. Playback position *wraps*, so if set to eg 13, the first 13 steps of the pattern will play, and step 1 will play at the next clock pulse. Pattern will also be reset to step 1 after the period set with the Global *Loop Length* parameter. Range 1 to 16
- **Slide Offset**: Offset channel playback position. Range 0 to 15 steps
- **Slide Jitter Scale**: Per-step random pattern-map coordinate offset scale. Allows the global *XY Jitter* offset amount to be scaled per-channel. Range 0.0 to 1.0
- **Slide Freeze Position**: Freeze XY Position for this channel. Per-channel *Length*, *Offset* and *Jitter Scale* still settings are still applied. ON/OFF

## Bline Rest

Bline *Rest*-channel parameters.

- **Slide Density**: Density of Rest triggers output. Range 0.0 (no triggers) to 1.0 (trigger on every step)
- **Slide Length**: Number of steps of channel pattern to play. Playback position *wraps*, so if set to eg 13, the first 13 steps of the pattern will play, and step 1 will play at the next clock pulse. Pattern will also be reset to step 1 after the period set with the Global *Loop Length* parameter. Range 1 to 16
- **Slide Offset**: Offset channel playback position. Range 0 to 15 steps
- **Slide Jitter Scale**: Per-step random pattern-map coordinate offset scale. Allows the global *XY Jitter* offset amount to be scaled per-channel. Range 0.0 to 1.0
- **Slide Freeze Position**: Freeze XY Position for this channel. Per-channel *Length*, *Offset* and *Jitter Scale* still settings are still applied. ON/OFF

## Bline Quantiser

Bline note quantiser parameters.

- **Scale**: 24 scales borrowed from Mutable Instruments. Scales
     - Chromatic
     - Ionian
     - Dorian
     - Phrygian
     - Lydian
     - Mixolydian
     - Aeolian Minor
     - Locrian
     - Blues Major
     - Blues Minor
     - Pentatonic Major
     - Pentatonic Minor
     - Raga Bhiarav
     - Raga Shri
     - Raga Rupatavi
     - Raga Todi
     - Raga Kaafi
     - Raga Meg
     - Raga Malkauns
     - Raga Deepak
     - Folkish
     - Japanese
     - Gamelan
     - Whole Tone
- **Note Scale Shuffle**: Shuffle order of notes within each octave. 16 randomly-shuffled variations
- **Note Scale Rotate**: Progressively rotate step note values such that low notes become high and high notes become low. At centre setting, only the root note is output. Range 0.0 to 1.0
- **Octave Scale Rotate**: Progressively rotate step octaves values such that low octaves become high and high octaves become low. At centre setting, only the middle octave is output. Range 0.0 to 1.0
- **Preserve Root Note**: Root notes will not be transformed if set *on*. ON/OFF
- **Root Note**: C/C#/D/D#/E/F/F#/G/G#/A/A#/B
- **Octave**: -1/0/+1

## Bline Output

Select output module for pattern notes. Selecting an option will reveal a group of settings for the selected output (see next section).

- **Output Device**: Select pattern note output.
     + **Internal Synth**: Internal (unconvincing) 303 emulation. See *Bline Synth* section for parameters for this output device
     + **MIDI Basic**: MIDI note output. See *MIDI Basic* section for parameters for this output device

## Output Modules

Parameters for current output modules (selected in *Bline Output* group, as above).

- **Bline Synth**: All parameters operate in 0.0 to 127.0 range.

     + **Waveform**: Oscillator waveform. Continuously variable between Square and Sawtooth
     + **Sub Level**: Mix in a square wave 1 octave down
     + **Filter Cutoff**: Filter cutoff frequency
     + **Filter Resonance**: Filter resonance
     + **Filter Overdrive**
     + **Filter Envelope**: Amount of filter envelope modulation applied
     + **Envelope Decay**: Filter envelope decay time for unaccented notes. Accented notes have a fixed decay time equal to the minimum setting for this parameter (approx. 0.3 seconds)
     + **Accent**: Filter envelope modulation is increased on accented notes. Parameter sets scale of this increase
     + **Slide Time**: Length of portamento effect on slide notes
     + **Distortion**: Severity of distortion effect applied to synth output
     + **Amp**: Output volume
     + **Pan**: Left <> Right pan position. A value of 64 is central

- **MIDI Basic**: Parameters for MIDI output to external device. Parameter group available when *MIDI Basic* selected as output in *Bline Output*. Works best with software or hardware TB-303 emulator, and assumes high MIDI note velocity will trigger an accent effect, and overlapping notes will play in a *mono-legato* style. Other synthesisers many produce interesting results, but polyphonic synths without a mono-legato feature likely won't sound great. 

     + **Device**: MIDI output device
     + **Channel**: MIDI channel. Range 1 to 16
     + **Non-Accent Velocity**: Velocity of non-accent notes. Range 0 to 127
     + **Accent Velocity**: Velocity of accented notes. Range 0 to 127
     + **PANIC**: Send *All notes off* message to selected MIDI device

## Bline FX

Audio FX parameters. Currently Bline has a single audio effect - a stereo "ping-pong" delay created with Softcut.

     + **Delay Level ADC:** FX level for audio input
     + **Delay Level ADC:** FX level Bline builtin bassline synth engine
     + **Delay Time:** Softcut delay time
     + **Delay Feedback:** Softcut delay feedback

## Bline Configuration

Scripts configuration and utility options.

- **UI Options**:

     + **K3 Function**: Assign function to Norns hardware K3 button
          + **None**: K3 inactive
          + **Reset**: Reset whole pattern to first step on next clock pulse
          + **Start/Stop**: Start/stop playback (pattern will always start on step 1 when restarted)

- **Mapping Utilities**: MIDI Controller mapping functions. See *Controller Mapping* Wiki page for more details
     + **Clear MIDI Map**: Delete default MIDI controller map. Reload script after invoking this option
     + **Restore MIDI Map**: Restore default MIDI mapping. Reload script after invoking this option
