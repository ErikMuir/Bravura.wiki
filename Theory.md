`Theory` is the static class that comprises everything Bravura has to offer. 

## Internal Types
These are `public` classes with `internal` constructors, which means you *cannot* instantiate new instances of them. All instances are `static` and `readonly`, and are provided free of charge!
* Note
* Accidental
* Pitch
* Interval
* Key

## Public Types
These are `public` classes with `public` constructors, which means you *can* instantiate new instances of them. Although, you'll probably find most chord qualities and modes have already been provided as `static` and `readonly` properties. Chords and scales are all you, baby!
* Mode
* Scale
* ChordQuality
* Chord

## Properties
All of these properties are `static` and `readonly` and available for your enjoyment!

**Notes**
```
Theory.C
Theory.D
Theory.E
Theory.F
Theory.G
Theory.A
Theory.B
Theory.Notes (collection)
```
**Accidentals**
```
Theory.DoubleFlat
Theory.Flat
Theory.Natural
Theory.Sharp
Theory.DoubleSharp
Theory.Accidentals (collection)
```
**Pitches**
```
Theory.CDoubleFlat
Theory.DDoubleFlat
Theory.EDoubleFlat
Theory.FDoubleFlat
Theory.GDoubleFlat
Theory.ADoubleFlat
Theory.BDoubleFlat
Theory.DoubleFlats (collection)
Theory.CFlat
Theory.DFlat
Theory.EFlat
Theory.FFlat
Theory.GFlat
Theory.AFlat
Theory.BFlat
Theory.Flats (collection)
Theory.CNatural
Theory.DNatural
Theory.ENatural
Theory.FNatural
Theory.GNatural
Theory.ANatural
Theory.BNatural
Theory.Naturals (collection)
Theory.CSharp
Theory.DSharp
Theory.ESharp
Theory.FSharp
Theory.FSharp
Theory.GSharp
Theory.ASharp
Theory.BSharp
Theory.Sharps (collection)
Theory.CDoubleSharp
Theory.DDoubleSharp
Theory.EDoubleSharp
Theory.FDoubleSharp
Theory.GDoubleSharp
Theory.ADoubleSharp
Theory.BDoubleSharp
Theory.DoubleSharps (collection)
Theory.SignatureFlats (collection)
Theory.SignatureSharps (collection)
Theory.SignatureAccidentals (collection)
Theory.Accidentals (collection)
```
**Intervals**
```
Theory.PerfectUnison
Theory.PerfectUnison
Theory.AugmentedUnison
Theory.DiminishedSecond
Theory.MinorSecond
Theory.MajorSecond
Theory.AugmentedSecond
Theory.DiminishedThird
Theory.MinorThird
Theory.MajorThird
Theory.AugmentedThird
Theory.DiminishedFourth
Theory.PerfectFourth
Theory.AugmentedFourth
Theory.Tritone
Theory.DiminishedFifth
Theory.PerfectFifth
Theory.AugmentedFifth
Theory.DiminishedSixth
Theory.MinorSixth
Theory.MajorSixth
Theory.AugmentedSixth
Theory.DiminishedSeventh
Theory.MinorSeventh
Theory.MajorSeventh
Theory.AugmentedSeventh
Theory.DiminishedOctave
Theory.PerfectOctave
Theory.Intervals (collection)
```
**Keys**
```
Theory.CFlatMajor
Theory.CMajor
Theory.CSharpMajor
Theory.DFlatMajor
Theory.DMajor
Theory.EFlatMajor
Theory.EMajor
Theory.FMajor
Theory.FSharpMajor
Theory.GFlatMajor
Theory.GMajor
Theory.AFlatMajor
Theory.AMajor
Theory.BFlatMajor
Theory.BMajor
Theory.MajorKeys (collection)
Theory.CMinor
Theory.CSharpMinor
Theory.DMinor
Theory.DSharpMinor
Theory.EFlatMinor
Theory.EMinor
Theory.FMinor
Theory.FSharpMinor
Theory.GMinor
Theory.GSharpMinor
Theory.AFlatMinor
Theory.AMinor
Theory.ASharpMinor
Theory.BFlatMinor
Theory.BMinor
Theory.MinorKeys (collection)
Theory.Keys (collection)
```
**Modes**
```
Theory.Major
Theory.NaturalMinor
Theory.HarmonicMinor
Theory.MelodicMinor
Theory.MajorPentatonic
Theory.MinorPentatonic
Theory.Ionian
Theory.Dorian
Theory.Phrygian
Theory.Lydian
Theory.Mixolydian
Theory.Aeolian
Theory.Locrian
Theory.Modes (collection)
```
**Chord Qualities**
```
Theory.Sus2
Theory.Dim
Theory.Min
Theory.Maj
Theory.Aug
Theory.Sus4
Theory.Triads (collection)
Theory.Dim7
Theory.Min7Flat5
Theory.Min7
Theory.MinMaj7
Theory.Dom7Flat5
Theory.Dom7
Theory.Maj7
Theory.Add9
Theory.Add11
Theory.Dom7Sharp5
Theory.Maj7Sharp5
Theory.SeventhChords (collection)
Theory.Dim7Flat9
Theory.Min7Flat5Flat9
Theory.Min9Flat5
Theory.Min7Flat9
Theory.Min9
Theory.MinMaj9
Theory.Dom7Flat9
Theory.Dom9
Theory.Maj7Sharp9
Theory.Maj9
Theory.Maj9Sharp5
Theory.NinthChords (collection)
Theory.Dim7Flat9Flat11
Theory.Min7Flat5Flat9Flat11
Theory.Min11Flat5Flat9
Theory.Min11Flat5
Theory.Min11Flat9
Theory.Min11
Theory.Min9Sharp11
Theory.MinMaj11
Theory.Dom11Flat9
Theory.Dom11
Theory.Dom9Sharp11
Theory.Maj7Sharp9Sharp11
Theory.Maj11
Theory.Maj9Sharp11
Theory.Maj11Sharp5
Theory.Maj9Sharp5Sharp11
Theory.EleventhChords
Theory.Dim7Flat9Flat11Flat13
Theory.Min7Flat5Flat9Flat11Flat13
Theory.Min11Flat5Flat9Flat13
Theory.Min13Flat5Flat9
Theory.Min11Flat5Flat13
Theory.Min13Flat9
Theory.Min11Flat9Flat13
Theory.Min11Flat13
Theory.Min13
Theory.Min13Sharp11
Theory.MinMaj11Flat13
Theory.MinMaj13
Theory.Dom11Flat9Flat13
Theory.Dom11Flat13
Theory.Dom13
Theory.Dom13Sharp11
Theory.Maj13Sharp9Sharp11
Theory.Maj13
Theory.Maj13Sharp11
Theory.Maj13Sharp5
Theory.Maj13Sharp5Sharp11
Theory.ThirteenthChords (collection)
Theory.Dom7Flat5Flat9
Theory.Dom7Flat5Sharp9
Theory.Dom7Sharp5Flat9
Theory.Dom7Sharp5Sharp9
Theory.AlteredChords (collection)
Theory.Five
Theory.SixNine
Theory.ChordQualities (collection)
```