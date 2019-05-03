### General Information

This script is used as a base for different buttons used throughout the game. Compared to the `Touch` interaction in the Interactable script, this script allows a user to interact with a button only by coming into contact with the button

### Base Class

This script has MonoBehaviour as its base class.

### Variables

- `private Material inverse_mat`
  - This stores the opposite material than the button's current state. The button is red when un-pressed and blue when pressed.

### Functions

- `private void Start()`
  - Loads the `inverse_mat` Material to prepare for switching materials later
- `private void SwitchMaterial()`
  - Switches the material from its current material to the `inverse_mat`. Stores the old Material back in `inverse_mat`.
- `private void OnTriggerEnter(Collider other)`
  - `other` - The collider that entered this object's collider
  - Calls `Activate()` and `SwitchMaterial()` if the user's hand is the GameObject of the collider
- `private void OnTriggerExit(Collider other)`
  - `other` - The collider that entered this object's collider
  - Calls `SwitchMaterial()` if the user's hand is the GameObject of the collider
- `protected virtual void Activate()`
  - This function is intended to be overwritten by subclasses to provide functionality to the button
