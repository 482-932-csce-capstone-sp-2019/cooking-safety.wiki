### General Information

This script is used as an extension of Interactable but with a couple of added features. When a Tool is picked up, the hand model is hidden and the object is snapped to match the orientation of the hand. This makes tool's more natural to pickup and use for the user.

### Base Class

This script has Interactable as its base class. It overrides the `Touched` and `Untouched` functions.

### Functions

- `public override void Touched(Hand hand)`
  - `hand` - The hand that started touching it
  - Rotates and moves the object to the 'InteractionPoint' child object's transform
  - Disables hand rendering and attaches it to the hand
- `public override void Untouched(Hand hand)`
  - `hand` - The hand that stopped touching it
  - Reenables hand rendering, copies velocity from the hand to the tool, and detaches the tool from the hand.
