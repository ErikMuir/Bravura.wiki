An interval is a measure of the distance between two pitches. In Bravura, an `Interval` has the following properties:
* `Semitones` (e.g. 3, 7)
* `Accidental` (e.g. Flat, Natural)
* `NoteIndex` (e.g. 3, 5)
* `Name` (e.g. "Minor Third", "Perfect Fifth")
* `Symbol` (e.g. "m3", "P5")

The `Semitones` property is the most important part of an interval. 

The `Accidental` and `NoteIndex` properties work together in tandem to differentiate multiple intervals that may have the same `Semitones` value. For example, the Augmented Fifth and Minor Sixth intervals both have `Semitones = 8`, but the Augmented Fifth would have 
`Accidental = Theory.Sharp, NoteIndex = 5` 
and the Minor Sixth would have 
`Accidental = Theory.Flat, NoteIndex = 6`.