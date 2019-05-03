### General Information

This script is used to restart the Kitchen scene after a user reaches the Results scene. This can allow the user to easily restart the simulation to continue practicing.

### Base Class

This script has Button as its base class. It overrides the Activate button to provide its own functionality.

### Functions

- `protected override void Activate()`
  - This function clears the list of reasons in `Results.reasons` and sends the user back to the Kitchen scene.
