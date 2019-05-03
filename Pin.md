### General Information

This script is used for interacting with the pin on the fire extinguisher.

### Base Class

This script has Interactable as its base class. It overrides the `Touched` function.

### Functions

- `public override void Touched(Hand hand)`
  - `hand` - The hand that touched this object
  - Disables the `isKinematic` setting of the rigidbody and calls the base class version of `Touched`
