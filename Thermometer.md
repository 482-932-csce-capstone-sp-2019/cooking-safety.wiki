### General Information

This script is to add functionality to a thermometer. It can read the temperature of objects that enter its collider and shows it on the display of the thermometer.

### Base Class

This script has MonoBehaviour as its base class.

### Variables

- `public enum State`
  - `{None, Beef, Chicken}`
  - The current contamination state of the thermometer
- `TextMeshPro display`
  - The text display for the thermometer
- `public State last_touched`
  - The current state of the thermometer's contamination

### Functions

- `void Start()`
  - Sets `display`
- `State ConvertToState(Meat.Meats m)`
  - `m` - The state representation from the `Meat` class
  - Converts `Meat.Meats` enum to `State`
- `void OnTriggerEnter(Collider col)`
  - `col` - The collider that has entered this object's collider
  - Checks for cross contamination and fails if it has occurred
  - Updates `display` with the temperature of the object if it is Cookable

