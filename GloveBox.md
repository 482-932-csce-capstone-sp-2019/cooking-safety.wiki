### General Information

This script is used to make an object glove the user's hand when interacted with

### Base Class

This script has Interactable as its base class. It overrides the `Touched`, `Untouched`, and `Poked` functions.

### Functions

- `public override void Touched(Hand hand)`
  - `hand` - The hand that touched this object
  - Does nothing, but necessary to override the base class
- `public override void Untouched(Hand hand)`
  - `hand` - The hand that stopped touching this object
  - Does nothing, but necessary to override the base class
- `public override void Poked(Collider other)`
  - `hand` - The hand that poked this object
  - Tells the hand to update its hand state to gloved
