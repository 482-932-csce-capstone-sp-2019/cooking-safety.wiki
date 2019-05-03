### General Information

This script does a lot of the heavy lifting of gathering the controller inputs and applying them to our game. It helps also to apply realistic movement to objects we pick up and release.

### Base Class

This script has MonoBehaviour as its base class.

### Variables

- `private HandState handState`
  - Tracks the hand state of this object
- `public bool left`
  - Used to determine whether it is the left or right hand
- `SteamVR_Action_Boolean m_GrabAction`
  - The SteamVR interface for activating the trigger input
- `private SteamVR_Behaviour_Pose m_Pose`
  - The SteamVR interface for the controller
- `private FixedJoint m_Joint`
  - A fixed joint for attaching items to the hand when picked up
- `public Interactable m_CurrentInteractable`
  - What Interactable is currently in his hand
- `public List<Interactable> m_ContactInteractables`
  - What Interactables are nearby and able to get picked up

### Functions

- `private void Awake()`
  - Sets `m_Pose` and `m_Joint` for use throughout the simulation
- `private void Update()`
  - If inputs are made, then `Touch` or both `Poke` and `Untouch` are called depending on the input
- `private void OnTriggerEnter(Collider other)`
  - `other` - The collider that entered this object's collider
  - Adds Interactables that enter our collider to our list of Interactables
- `private void OnTriggerExit(Collider other)`
  - `other` - The collider that entered this object's collider
  - Removes Interactables that exit our collider from our list of Interactables
- `public void Attach(Interactable interactable)`
  - `interactable` - The interactable to attach
  - Connects the interactable to the Hand's fixed joint
- `public void Detach()`
  - Removes the interactable from the Hand's fixed joint
- `public void Touch()`
  - Calls the Interactable's `Touched` function so it can know when it has been touched
    - Provides another type of input while avoiding multiple SteamVR input mappings
- `public void Untouch()`
  - Calls the Interactable's `Untouched` function so it can know when it has been untouched
- `public void Poke()`
  - Calls `Poked` on the current Interactable
    - Another form of input, used mainly for immovable object interactions
- `public void copyVelocity(Interactable interactable)`
  - `interactable` - The interactable to copy the velocity to
  - Copies the velocity of the hand to an interactable
  - Used to make the release of Interactable's more natural
- `private Interactable getNearestInteractable()`
  - Gets the nearest interactable within the Hand's collider
