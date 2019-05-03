### General Information

This script is used to reset Interactable objects to their initial position in the scene. Since the VR setup has a limited space, some objects can fall beyond the user's reach. This script helps make the interface more user friendly and prevents losing objects that can prevent them from finishing the simulation.

### Base Class

This script has MonoBehaviour as its base class.

### Functions

- `void OnTriggerEnter(Collider other)`
  - `other` - The collider that entered this object's collider
  - Calls the `Reset` function on the object that entered if it is Interactable
