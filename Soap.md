### General Information

This script is used to represent soap in the kitchen. It is used as part of the process to clean your hands.

### Base Class

This script has Interactable as its base class. It overrides the `Touched`, `Untouched`, and `Poked` functions.

### Functions

- `public override Touched(Hand hand)`
  - `hand` - The hand that started touching it
  - Does nothing, needed to override base class function
- `public override Untouched(Hand hand)`
  - `hand` - The hand that stopped touching it
  - Does nothing, needed to override base class function
- `public override Poked(Hand hand)`
  - `hand` - The hand that poked it
  - Soaps the hand that touched it

