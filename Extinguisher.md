### General Information

This script is used to track where the fire extinguisher is spraying. When a Fire is hit by the spray, it starts to be extinguished.

### Base Class

This script has MonoBehaviour as its base class.

### Variables

- `private List<Fire> fires`
  - This stores the current fires in the path of our fire extinguisher's spray

### Functions

- `void Update()`
  - For each fire in our list of fires, call `Extinguish()` to put out part of that fire.
- `private void OnTriggerEnter(Collider other)`
  - `other` - The collider that entered this object's collider
  - Adds Fire objects to our list
- `private void OnTriggerExit(Collider other)`
  - `other` - The collider that entered this object's collider
  - Removes Fire objects from our list
