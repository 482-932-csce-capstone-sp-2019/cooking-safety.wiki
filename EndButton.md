### General Information

This script is for a button used by the user to manually end the simulation and give them their results. This also is where we check proper temperatures of the meats in our scene.

### Base Class

This script has Button as its base class. It overrides the `Activate()` function to provide it's own functionality.

### Functions

- `protected override void Activate()`
  - This function calls our other function `checkCookedTemp()` and loads the Results scene.
- `public void checkCookedTemp()`
  - This function finds the beef and chicken patties in the scene, checks to see if it was cooked above the required temperature, and sends the Results and the user to the Results scene.
