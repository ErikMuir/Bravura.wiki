A `Pitch` is essentially the combination of a `Note` and an `Accidental`. 

Similar to a `Note`, a `Pitch` also has a property called `SemitonesAboveC`, which is basically just ```Note.SemitonesAboveC + Accidental.SemitonesAwayFromNatural```. If the result is greater than 11 it just rolls around to the beginning again. So 12 becomes 0, 13 becomes 1, and so on.

Coming soon:
* Logical
* Lower
* Higher
* EnharmonicallyEqual