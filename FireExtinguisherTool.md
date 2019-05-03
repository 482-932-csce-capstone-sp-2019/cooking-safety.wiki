### General Information

This script is used to slightly adjust the interaction of the fire extinguisher compared to a basic Tool.

### Base Class

This script has Tool as its base class. It overrides the `Touched` function of Tool.

### Variables

- `private bool pin_pulled`
  - Tracks whether the object has had the pin pulled yet or not
- `private Pin pin`
  - The Pin associated with the fire extinguisher

### Functions

- `public void Awake()`
  - Sets the `pin` variable to the child GameObject's `Pin` object
- `public override void Touched(Hand hand)`
  - `hand` - The hand that touched this object
  - If the pin hasn't been pulled yet and is being held, then the user pulls the pin to enable usage of the fire extinguisher
