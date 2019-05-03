### General Information

This script is used to help track when meat is touched in the game. We use this to help with determining if the user has washed their hands before interacting with the meat. Additionally, this script checks to see if two meats of different kinds touch to recognize when a cross-contamination failure occurs.

### Base Class

This script has Snapping as its base class. We then override `Touched` to call our extra function for recognizing we touched meat.

### Variables

- `public enum Meats`
  - `{Beef, Chicken}`
  - Enum meant for classifying what type of meat a Meat object is
- `public Meats my_meat`
  - Variable set in the Unity editor for what kind of meat the object is

### Functions

- `public override void Touched(Hand hand)`
  - `hand` - The hand that touched this object
  - Overrides the `Snapping` version of this function
- `private void Touch_Meat(Hand hand)`
  - `hand` - The hand that touched this meat object
- `void OnCollisionEnter(Collision col)`
  - `col` - The collision object that describes the collision with this meat object's collider
  - Note: to prevent multiple failures, we only record the failure from the Chicken version of the meat. If more meat types are introduced, a different solution will be required.
