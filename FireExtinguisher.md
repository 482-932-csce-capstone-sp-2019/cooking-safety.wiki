### General Information

This script is used to control the fire extinguisher object. It also determines when the child GameObject with the `Extinguisher` script is enabled or disabled based on user input.

### Base Class

This script has MonoBehaviour as its base class.

### Variables

- `GameObject extinguisher`
  - The child object with the extinguisher script and particle system
- `Interactable m_Interactable`
  - The Interactable script used to see if the object is currently being held by the user
- `public SteamVR_Action_Boolean m_ActivateAction`
  - The SteamVR Action interface used to determine if the user has pressed down the Activate button
- `private bool lastFrameOn`
  - Flag used to check whether we need to disable the Extinguisher script while the button is not pressed

### Functions

- `void Awake()`
  - Disables the extinguisher game object so it is only enabled when the user is activating the fire extinguisher
- `void Update()`
  - If the object is being held, then call `StartExtinguish()` or `StopExtinuish()` depending on the current user's input
- `private void StartExtinguish()`
  - Enables the extinguisher GameObject
- `private void StopExtinguish()`
  - If the extinguisher was on in the last frame, disable the extinguisher
