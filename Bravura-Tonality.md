*** ***This documentation is no longer accurate. It will be updated soon.*** ***

`Tonality` is the static class that comprises everything Bravura has to offer. 

## Internal Types
These are `public` classes with `internal` constructors, which means you *cannot* instantiate new instances of them. All instances are `static` and `readonly`, and are provided free of charge!
* Note
* Accidental
* Pitch
* Interval
* Key

## Public Types
These are `public` classes with `public` constructors, which means you *can* instantiate new instances of them. Although, you'll probably find most chord qualities and modes have already been provided as `static readonly` properties. Chords and scales are all you, baby!
* Mode
* Scale
* ChordQuality
* Chord

## Properties
All of these properties are `public static readonly` and available for your enjoyment!

### Notes
```
Tonality.C
Tonality.D
Tonality.E
Tonality.F
Tonality.G
Tonality.A
Tonality.B
Tonality.Notes (collection)
```
### Accidentals
```
Tonality.DoubleFlat
Tonality.Flat
Tonality.Natural
Tonality.Sharp
Tonality.DoubleSharp
Tonality.Accidentals (collection)
```
### Pitches
```
Tonality.CDoubleFlat
Tonality.DDoubleFlat
Tonality.EDoubleFlat
Tonality.FDoubleFlat
Tonality.GDoubleFlat
Tonality.ADoubleFlat
Tonality.BDoubleFlat
Tonality.DoubleFlats (collection)
Tonality.CFlat
Tonality.DFlat
Tonality.EFlat
Tonality.FFlat
Tonality.GFlat
Tonality.AFlat
Tonality.BFlat
Tonality.Flats (collection)
Tonality.CNatural
Tonality.DNatural
Tonality.ENatural
Tonality.FNatural
Tonality.GNatural
Tonality.ANatural
Tonality.BNatural
Tonality.Naturals (collection)
Tonality.CSharp
Tonality.DSharp
Tonality.ESharp
Tonality.FSharp
Tonality.FSharp
Tonality.GSharp
Tonality.ASharp
Tonality.BSharp
Tonality.Sharps (collection)
Tonality.CDoubleSharp
Tonality.DDoubleSharp
Tonality.EDoubleSharp
Tonality.FDoubleSharp
Tonality.GDoubleSharp
Tonality.ADoubleSharp
Tonality.BDoubleSharp
Tonality.DoubleSharps (collection)
Tonality.SignatureFlats (collection)
Tonality.SignatureSharps (collection)
Tonality.SignatureAccidentals (collection)
Tonality.Accidentals (collection)
```
### Intervals
```
Tonality.PerfectUnison
Tonality.PerfectUnison
Tonality.AugmentedUnison
Tonality.DiminishedSecond
Tonality.MinorSecond
Tonality.MajorSecond
Tonality.AugmentedSecond
Tonality.DiminishedThird
Tonality.MinorThird
Tonality.MajorThird
Tonality.AugmentedThird
Tonality.DiminishedFourth
Tonality.PerfectFourth
Tonality.AugmentedFourth
Tonality.Tritone
Tonality.DiminishedFifth
Tonality.PerfectFifth
Tonality.AugmentedFifth
Tonality.DiminishedSixth
Tonality.MinorSixth
Tonality.MajorSixth
Tonality.AugmentedSixth
Tonality.DiminishedSeventh
Tonality.MinorSeventh
Tonality.MajorSeventh
Tonality.AugmentedSeventh
Tonality.DiminishedOctave
Tonality.PerfectOctave
Tonality.Intervals (collection)
```
### Keys
```
Tonality.CFlatMajor
Tonality.CMajor
Tonality.CSharpMajor
Tonality.DFlatMajor
Tonality.DMajor
Tonality.EFlatMajor
Tonality.EMajor
Tonality.FMajor
Tonality.FSharpMajor
Tonality.GFlatMajor
Tonality.GMajor
Tonality.AFlatMajor
Tonality.AMajor
Tonality.BFlatMajor
Tonality.BMajor
Tonality.MajorKeys (collection)
Tonality.CMinor
Tonality.CSharpMinor
Tonality.DMinor
Tonality.DSharpMinor
Tonality.EFlatMinor
Tonality.EMinor
Tonality.FMinor
Tonality.FSharpMinor
Tonality.GMinor
Tonality.GSharpMinor
Tonality.AFlatMinor
Tonality.AMinor
Tonality.ASharpMinor
Tonality.BFlatMinor
Tonality.BMinor
Tonality.MinorKeys (collection)
Tonality.Keys (collection)
```
### Modes
```
Tonality.Major
Tonality.NaturalMinor
Tonality.HarmonicMinor
Tonality.MelodicMinor
Tonality.MajorPentatonic
Tonality.MinorPentatonic
Tonality.Ionian
Tonality.Dorian
Tonality.Phrygian
Tonality.Lydian
Tonality.Mixolydian
Tonality.Aeolian
Tonality.Locrian
Tonality.Modes (collection)
```
### Chord Qualities
```
Tonality.Sus2
Tonality.Dim
Tonality.Min
Tonality.Maj
Tonality.Aug
Tonality.Sus4
Tonality.Triads (collection)
Tonality.Dim7
Tonality.Min7Flat5
Tonality.Min7
Tonality.MinMaj7
Tonality.Dom7Flat5
Tonality.Dom7
Tonality.Maj7
Tonality.Add9
Tonality.Add11
Tonality.Dom7Sharp5
Tonality.Maj7Sharp5
Tonality.SeventhChords (collection)
Tonality.Dim7Flat9
Tonality.Min7Flat5Flat9
Tonality.Min9Flat5
Tonality.Min7Flat9
Tonality.Min9
Tonality.MinMaj9
Tonality.Dom7Flat9
Tonality.Dom9
Tonality.Maj7Sharp9
Tonality.Maj9
Tonality.Maj9Sharp5
Tonality.NinthChords (collection)
Tonality.Dim7Flat9Flat11
Tonality.Min7Flat5Flat9Flat11
Tonality.Min11Flat5Flat9
Tonality.Min11Flat5
Tonality.Min11Flat9
Tonality.Min11
Tonality.Min9Sharp11
Tonality.MinMaj11
Tonality.Dom11Flat9
Tonality.Dom11
Tonality.Dom9Sharp11
Tonality.Maj7Sharp9Sharp11
Tonality.Maj11
Tonality.Maj9Sharp11
Tonality.Maj11Sharp5
Tonality.Maj9Sharp5Sharp11
Tonality.EleventhChords
Tonality.Dim7Flat9Flat11Flat13
Tonality.Min7Flat5Flat9Flat11Flat13
Tonality.Min11Flat5Flat9Flat13
Tonality.Min13Flat5Flat9
Tonality.Min11Flat5Flat13
Tonality.Min13Flat9
Tonality.Min11Flat9Flat13
Tonality.Min11Flat13
Tonality.Min13
Tonality.Min13Sharp11
Tonality.MinMaj11Flat13
Tonality.MinMaj13
Tonality.Dom11Flat9Flat13
Tonality.Dom11Flat13
Tonality.Dom13
Tonality.Dom13Sharp11
Tonality.Maj13Sharp9Sharp11
Tonality.Maj13
Tonality.Maj13Sharp11
Tonality.Maj13Sharp5
Tonality.Maj13Sharp5Sharp11
Tonality.ThirteenthChords (collection)
Tonality.Dom7Flat5Flat9
Tonality.Dom7Flat5Sharp9
Tonality.Dom7Sharp5Flat9
Tonality.Dom7Sharp5Sharp9
Tonality.AlteredChords (collection)
Tonality.Five
Tonality.SixNine
Tonality.ChordQualities (collection)
```