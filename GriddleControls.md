### General Information

This script is used to turn on and off the griddle using external controls. This helped make the input to turn on and off the griddle more natural for the user.

### Base Class

This script has Interactable as its base class. It overrides the `Touched`, `Untouched`, and `Poked` functions.

### Variables

- `private bool griddle_on`
  - Keeping track of the griddle's current state

### Functions

- `new void Start()`
  - Calls the `Start` function from the base class and sets the `griddle_on` flag to false
- `public override void Touched(Hand hand)`
  - `hand` - The hand that touched this object
  - Does nothing, needed to override from base class
- `public override void Untouched(Hand hand)`
  - `hand` - The hand that stopped touching this object
  - Does nothing, needed to override from base class
- `public override void Poked(Hand hand)`
  - `hand` - The hand that poked this object
  - Updates the visuals of the controls to show the change of griddle state
  - Uses the `griddle_on` flag to determine what rotation and settings need to be made
