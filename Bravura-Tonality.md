Bravura.Tonality provides all the harmonic building blocks of music.

## Internal Types
These are `public` classes with `internal` constructors, which means you *cannot* instantiate new instances of them. All instances are `static` and `readonly`, and are provided free of charge!
* Note
* Accidental
* Pitch
* Key

## Public Types
These are `public` classes with `public` constructors, which means you *can* instantiate new instances of them. Although, you'll probably find most intervals, chord qualities, and modes have already been provided as `static readonly` instances. Chords and scales are all you, baby!
* Interval
* ChordQuality
* Chord
* Mode
* Scale

## Static Read-Only Properties
Most of the internal and public types listed above have `static` classes associated with them that expose `public static readonly` properties which are available for your enjoyment!

### Notes
```
Notes.C
Notes.D
Notes.E
Notes.F
Notes.G
Notes.A
Notes.B
Notes.MusicalAlphabet (read-only ordered dictionary)
```
### Accidentals
```
Accidentals.DoubleFlat
Accidentals.Flat
Accidentals.Natural
Accidentals.Sharp
Accidentals.DoubleSharp

Accidentals.AllAccidentals (collection)
```
### Pitches
```
// Double Flats
Pitches.CDoubleFlat
Pitches.DDoubleFlat
Pitches.EDoubleFlat
Pitches.FDoubleFlat
Pitches.GDoubleFlat
Pitches.ADoubleFlat
Pitches.BDoubleFlat

// Flats
Pitches.CFlat
Pitches.DFlat
Pitches.EFlat
Pitches.FFlat
Pitches.GFlat
Pitches.AFlat
Pitches.BFlat

// Naturals
Pitches.CNatural
Pitches.DNatural
Pitches.ENatural
Pitches.FNatural
Pitches.GNatural
Pitches.ANatural
Pitches.BNatural

// Sharps
Pitches.CSharp
Pitches.DSharp
Pitches.ESharp
Pitches.FSharp
Pitches.FSharp
Pitches.GSharp
Pitches.ASharp
Pitches.BSharp

// Double Sharps
Pitches.CDoubleSharp
Pitches.DDoubleSharp
Pitches.EDoubleSharp
Pitches.FDoubleSharp
Pitches.GDoubleSharp
Pitches.ADoubleSharp
Pitches.BDoubleSharp

// Collections
Pitches.DoubleFlats (collection)
Pitches.Flats (collection)
Pitches.Naturals (collection)
Pitches.Sharps (collection)
Pitches.DoubleSharps (collection)
Pitches.SignatureFlats (collection)
Pitches.SignatureSharps (collection)
Pitches.SignatureAccidentals (collection)
Pitches.AllPitches (collection)
```
### Intervals
```
Intervals.PerfectUnison
Intervals.PerfectUnison
Intervals.AugmentedUnison
Intervals.DiminishedSecond
Intervals.MinorSecond
Intervals.MajorSecond
Intervals.AugmentedSecond
Intervals.DiminishedThird
Intervals.MinorThird
Intervals.MajorThird
Intervals.AugmentedThird
Intervals.DiminishedFourth
Intervals.PerfectFourth
Intervals.AugmentedFourth
Intervals.Tritone
Intervals.DiminishedFifth
Intervals.PerfectFifth
Intervals.AugmentedFifth
Intervals.DiminishedSixth
Intervals.MinorSixth
Intervals.MajorSixth
Intervals.AugmentedSixth
Intervals.DiminishedSeventh
Intervals.MinorSeventh
Intervals.MajorSeventh
Intervals.AugmentedSeventh
Intervals.DiminishedOctave
Intervals.PerfectOctave

Intervals.AllIntervals (collection)
```
### Keys
```
// Major Keys
Keys.CFlatMajor
Keys.CMajor
Keys.CSharpMajor
Keys.DFlatMajor
Keys.DMajor
Keys.EFlatMajor
Keys.EMajor
Keys.FMajor
Keys.FSharpMajor
Keys.GFlatMajor
Keys.GMajor
Keys.AFlatMajor
Keys.AMajor
Keys.BFlatMajor
Keys.BMajor

// Minor Keys
Keys.CMinor
Keys.CSharpMinor
Keys.DMinor
Keys.DSharpMinor
Keys.EFlatMinor
Keys.EMinor
Keys.FMinor
Keys.FSharpMinor
Keys.GMinor
Keys.GSharpMinor
Keys.AFlatMinor
Keys.AMinor
Keys.ASharpMinor
Keys.BFlatMinor
Keys.BMinor

// Collections
Keys.MajorKeys (collection)
Keys.MinorKeys (collection)
Keys.AllKeys (collection)
```
### Modes
```
Modes.Major
Modes.NaturalMinor
Modes.HarmonicMinor
Modes.MelodicMinor
Modes.MajorPentatonic
Modes.MinorPentatonic
Modes.Ionian
Modes.Dorian
Modes.Phrygian
Modes.Lydian
Modes.Mixolydian
Modes.Aeolian
Modes.Locrian

Modes.AllModes (collection)
```
### Chord Qualities
```
// Triads
ChordQualities.Sus2
ChordQualities.Dim
ChordQualities.Min
ChordQualities.Maj
ChordQualities.Aug
ChordQualities.Sus4

// Seventh Chords
ChordQualities.Dim7
ChordQualities.Min7Flat5
ChordQualities.Min7
ChordQualities.MinMaj7
ChordQualities.Dom7Flat5
ChordQualities.Dom7
ChordQualities.Maj7
ChordQualities.Dom7Sharp5
ChordQualities.Maj7Sharp5

// Ninth Chords
ChordQualities.Dim7Flat9
ChordQualities.Min7Flat5Flat9
ChordQualities.Min9Flat5
ChordQualities.Min7Flat9
ChordQualities.Min9
ChordQualities.MinMaj9
ChordQualities.Dom7Flat9
ChordQualities.Dom7Sharp9
ChordQualities.Dom7Flat5Flat9
ChordQualities.Dom7Flat5Sharp9
ChordQualities.Dom7Sharp5Flat9
ChordQualities.Dom7Sharp5Sharp9
ChordQualities.Dom9
ChordQualities.Maj7Sharp9
ChordQualities.Maj9
ChordQualities.Maj9Sharp5

// Eleventh Chords
ChordQualities.Dim7Flat9Flat11
ChordQualities.Min7Flat5Flat9Flat11
ChordQualities.Min11Flat5Flat9
ChordQualities.Min11Flat5
ChordQualities.Min11Flat9
ChordQualities.Min11
ChordQualities.Min9Sharp11
ChordQualities.MinMaj11
ChordQualities.Dom11Flat9
ChordQualities.Dom11
ChordQualities.Dom9Sharp11
ChordQualities.Maj7Sharp9Sharp11
ChordQualities.Maj11
ChordQualities.Maj9Sharp11
ChordQualities.Maj11Sharp5
ChordQualities.Maj9Sharp5Sharp11

// Thirteenth Chords
ChordQualities.Dim7Flat9Flat11Flat13
ChordQualities.Min7Flat5Flat9Flat11Flat13
ChordQualities.Min11Flat5Flat9Flat13
ChordQualities.Min13Flat5Flat9
ChordQualities.Min11Flat5Flat13
ChordQualities.Min13Flat9
ChordQualities.Min11Flat9Flat13
ChordQualities.Min11Flat13
ChordQualities.Min13
ChordQualities.Min13Sharp11
ChordQualities.MinMaj11Flat13
ChordQualities.MinMaj13
ChordQualities.Dom11Flat9Flat13
ChordQualities.Dom11Flat13
ChordQualities.Dom13
ChordQualities.Dom13Sharp11
ChordQualities.Maj13Sharp9Sharp11
ChordQualities.Maj13
ChordQualities.Maj13Sharp11
ChordQualities.Maj13Sharp5
ChordQualities.Maj13Sharp5Sharp11

// Other Chords
ChordQualities.Add9
ChordQualities.Add11
ChordQualities.SixNine
ChordQualities.Five
ChordQualities.Tritone

// Collections
ChordQualities.Triads (collection)
ChordQualities.SeventhChords (collection)
ChordQualities.NinthChords (collection)
ChordQualities.EleventhChords (collection)
ChordQualities.ThirteenthChords (collection)
ChordQualities.AllChordQualities (collection)
```