### General Information

This script is used to help track when bread is touched in the game. We use this to help with determining if the user has washed their hands before interacting with the bread.

### Base Class

This script has Snapping as its base class. We then override `Touched` to call our extra function for recognizing we touched bread.

### Functions

- `public override void Touched(Hand hand)`
  - `hand` - The hand that touched this object
  - Overrides the `Snapping` version of this function
- `private void Touch_Bread(Hand hand)`
  - `hand` - The hand that touched this bread object
