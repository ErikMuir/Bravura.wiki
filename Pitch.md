Before we can talk about **Pitches**, we first need to define **Notes** and **Accidentals**.

## Note
A `Note` is essentially a letter and a number. The letter should be obvious, I mean, we're talking about a musical note here. The number represents how many half-steps (semitones) it is above C. Why C? Well, we needed to choose a note as a frame of reference, and since the key of C has no sharps or flats it just seemed like the "natural" choice. ;)

**The 7 notes and their semitone values:**
* C = 0 semitones
* D = 2 semitones
* E = 4 semitones
* F = 5 semitones
* G = 7 semitones
* A = 9 semitones
* B = 11 semitones

## Accidental
An `Accidental` is essentially a name, a number, and a symbol. The number represents how many half-steps (semitones) away from Natural that it will change the Note that it's paired with.

**The 5 accidentals and their semitone values:**
* Double Flat = -2 semitones
* Flat = -1 semitones
* Natural = 0 semitones
* Sharp = 1 semitones
* Double Sharp = 2 semitones

## Pitch
A `Pitch` is essentially the combination of a `Note` and an `Accidental`. 

It, too, has a property called `SemitonesAboveC` which is basically just ```Note.SemitonesAboveC + Accidental.SemitonesAwayFromNatural```. If the result is greater than 11 it just rolls around to the beginning again. So 12 would become 0, 13 would become 1, and so on.