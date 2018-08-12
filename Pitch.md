Before we can talk about Pitches, we need to define **Notes** and **Accidentals** first.

## Notes
There are 7 notes in music, or at least as far as Bravura is concerned. The Note struct consists of a letter ( `char` ) and a number ( `short` ). The letter should be obvious. I mean, we're talking about a musical note here. The number represents how many half-steps (semitones) it is above C natural. Why C natural? Well we needed a way to measure the distance between the notes so why not pick C as the base?

**So here are the 7 notes and their semitone values:**
* C = 0 semitones
* D = 2 semitones
* E = 4 semitones
* F = 5 semitones
* G = 7 semitones
* A = 9 semitones
* B = 11 semitones

## Accidentals

