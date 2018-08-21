A `Pitch` is essentially the combination of a `Note` and an `Accidental`. 

### SemitonesAboveC
Similar to a `Note`, a `Pitch` also has a property called `SemitonesAboveC`, which is basically just ```Note.SemitonesAboveC + Accidental.SemitonesAwayFromNatural```. If the result is greater than 11 it just rolls around to the beginning again. So 12 becomes 0, 13 becomes 1, and so on.

### EnharmonicallyEqual
A boolean method that takes in another `Pitch` and returns `true` if the two are enharmonically equal, i.e. they have the same `SemitonesAboveC`.

### Logical
A method that tries to find an enharmonically equal `Pitch` whose `Accidental` is closer to `Natural`. If none exists then it just returns the same `Pitch`. For example: 
* The logical pitch of B Double Flat would be A Natural
* The logical pitch of B Flat would be B Flat
* The logical pitch of B Natural would be B Natural
* The logical pitch of B Sharp would be C Natural
* The logical pitch of B Double Sharp would be C Sharp