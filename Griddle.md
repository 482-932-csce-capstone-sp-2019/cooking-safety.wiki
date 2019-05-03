### General Information

This script is used to cook `Cookable` objects inside of it's collider.

### Base Class

This script has MonoBehaviour as its base class.

### Variables

- `AudioSource aud`
  - The audio source to play sizzling sounds from when a `Cookable` is on the griddle

### Functions

- `public void TurnOn()`
  - Switches a flag to true and starts cooking all objects currently on the griddle
- `public void TurnOn()`
  - Switches a flag to false and stops cooking all objects currently on the griddle
- `private void OnTriggerEnter(Collider other)`
  - `other` - The collider that entered this object's collider
  - Starts cooking the object if if is Cookable and play's a sizzling noise
- `private void OnTriggerExit(Collider other)`
  - `other` - The collider that entered this object's collider
  - Stops cooking the object if it is Cookable
