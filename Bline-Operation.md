Key parameters have been exposed in a series of pages on the Norns display, and can be edited using the hardware's encoders and buttons.

## Basic UI Operation

* **E1**: Change UI page
* **E2**: Edit Param 1
* **E3**: Edit Param 2
* **K2**: Toggle Param group
* **K3**: Assignable in Menu (unassigned by default)

Not all available parameters are exposed in the UI. Other params can be accessed from the Norns Menu and (ideally) mapped to a MIDI controller (details below).

## Bline Display Parameter Page Anatomy

[[https://github.com/toneburst/bline/blob/main/screenshots/display_anatomy.png]]

- ![#f03c15](https://via.placeholder.com/10/cc6666/cc6666.png) **Top Bar**: Script title and current tempo
- ![#f03c15](https://via.placeholder.com/10/ffcc33/ffcc33.png) **Pattern Display**: Displays values for 5 pattern channels on the left of the display
     - Note (n) channel
     - Octave (o) channel
     - Accent (a) channel
     - Slide (s) channel
     - Rest (r) channel
- ![#f03c15](https://via.placeholder.com/15/99cc33/99cc33.png) **Parameter Pages**: Displays selectable "pages" containing parameters that can be selected and edited using the Norns hardware buttons and encoders.
- ![#f03c15](https://via.placeholder.com/15/33ccff/33ccff.png) **Note-Status Bar**: Displays information about the current step. From left to right
     - Octave (low (-), centre (), high (+))
     - Note
     - (a)ccent
     - (s)lide
     - (r)est

## UI Pages And Parameters

Here is a brief rundown of the parameters exposed on the Bline screen UI pages. There's a lot of repetition, but I've included all parameters for the sake of completeness.

### 1. overview

This page shows a preview of the current state of the 5 patterns, and a visualisation of the current XY position on the Pattern Map. E2 and E3 set X and Y coordinates (not shown numerically). K2 is inactive on this page

[[https://github.com/toneburst/bline/blob/main/screenshots/page_01_overview.png]]

### 2. global

This screen contains global settings for the entire pattern.

[[https://github.com/toneburst/bline/blob/main/screenshots/page_02_global.png]]

   * Top line
     * X: X Coordinate
     * Y: Y Coordinate
   * Bottom line
     * RST: Master Reset. Counters for all channels are reset to start after this period. Available lengths are 1/2 bar, 1, 2, 4, 8 and 16 bars
     * RND: Scale of per-step random coordinate offset (jitter/chaos). Can be scaled per-channel (see below)

### 3. note

This page contains settings for the note channel.

[[https://github.com/toneburst/bline/blob/main/screenshots/page_03_note.png]]

   * Top line
     * ROT: Note-rotate. Progressively invert note values, such that high notes become low, and low notes become high. At mid value, only the root note of the current scale is heard
     * RND: Scale coordinate randomisation. This value attenuates the Master RND amount set on the GLOBAL page, so high values will have no effect if master RND is set to 0
   * Bottom line
     * LEN: Pattern length. Pattern will loop at this length, enabling poly-metric patterns to be created. Pattern will be reset to start as set by RST parameter
     * OFS: Pattern offset

### 4. octave

Settings for the octave channel.

[[https://github.com/toneburst/bline/blob/main/screenshots/page_04_octave.png]]

   * Top line
     * ROT: Octave-rotate. Progressively invert octave values, such that high octaves become low, and low octaves become high. At mid value, only the centre octave is output
     * RND: Scale coordinate randomisation. This value attenuates the Master RND amount set on the GLOBAL page, so high values will have no effect if master RND is set to 0
   * Bottom line
     * LEN: Pattern length. Pattern will loop at this length, enabling poly-metric patterns to be created. Pattern will be reset to start as set by RST parameter
     * OFS: Pattern offset

### 5. accent

Settings for the accent channel.

[[https://github.com/toneburst/bline/blob/main/screenshots/page_05_accent.png]]

   * Top line
     * DEN: Density of accent triggers. Higher values produce more triggers
     * RND: Scale coordinate randomisation. This value attenuates the Master RND amount set on the GLOBAL page, so high values will have no effect if master RND is set to 0
   * Bottom line
     * LEN: Pattern length. Pattern will loop at this length, enabling poly-metric patterns to be created. Pattern will be reset to start as set by RST parameter
     * OFS: Pattern offset

### 6. slide

Settings for the slide channel.

[[https://github.com/toneburst/bline/blob/main/screenshots/page_06_slide.png]]

   * Top line
     * DEN: Density of slide triggers. Higher values produce more triggers
     * RND: Scale coordinate randomisation. This value attenuates the Master RND amount set on the GLOBAL page, so high values will have no effect if master RND is set to 0
   * Bottom line
     * LEN: Pattern length. Pattern will loop at this length, enabling poly-metric patterns to be created. Pattern will be reset to start as set by RST parameter
     * OFS: Pattern offset

### 7. rest

Settings for the rest channel.

[[https://github.com/toneburst/bline/blob/main/screenshots/page_07_rest.png]]

   * Top line
     * DEN: Density of rest steps. Higher values produce more rests (ie fewer notes - so in that sense this this control works in the opposite way to the accent and slide channels)
     * RND: Scale coordinate randomisation. This value attenuates the Master RND amount set on the GLOBAL page, so high values will have no effect if master RND is set to 0
   * Bottom line
     * LEN: Pattern length. Pattern will loop at this length, enabling poly-metric patterns to be created. Pattern will be reset to start as set by RST parameter
     * OFS: Pattern offset

### 8. quantiser

This page contains settings for Bline's Quantiser module.

[[https://github.com/toneburst/bline/blob/main/screenshots/page_08_quantiser.png]]

* Top line
     * SCL: Scale. 24 scales borrowed from Mutable Instruments
          - 1 Chromatic
          - 2 Ionian
          - 3 Dorian
          - 4 Phrygian
          - 5 Lydian
          - 6 Mixolydian
          - 7 Aeolian Minor
          - 8 Locrian
          - 9 Blues Major
          - 10 Blues Minor
          - 11 Pentatonic Major
          - 12 Pentatonic Minor
          - 13 Raga Bhiarav
          - 14 Raga Shri
          - 15 Raga Rupatavi
          - 16 Raga Todi
          - 17 Raga Kaafi
          - 18 Raga Meg
          - 19 Raga Malkauns
          - 20 Raga Deepak
          - 21 Folkish
          - 22 Japanese
          - 23 Gamelan
          - 24 Whole Tone
     * SFL: Note-index shuffle. Shuffle the order of the notes within each octave. Generate 16 different variations on the same note pattern
* Bottom line
     * RT: Root note of scale
     * OCT: Octave-shift

