### General Information

This script is the base class for all objects that can be interacted with in the scene. 

### Base Class

This script has MonoBehaviour as its base class.

### Variables

- `public Hand m_ActiveHand`
  - The current Hand holding the object
- `private Vector3 originalPosition`
  - The original position of the object
- `private Quaternion originalRotation`
  - The original rotation of the object

### Functions

- `public void Start()`
  - Stores the data of the object's starting transform
- `public void Reset()`
  - Reset's the object to it's initial position, rotation, and velocity
- `public virtual void Touched(Hand hand)`
  - `hand` - The hand that started touching it
  - Virtual function to be overwritten by child classes if they want specific functionality to happen when touched
- `public virtual void Untouched(Hand hand)`
  - `hand` - The hand that stopped touching it
  - Virtual function to be overwritten by child classes if they want specific functionality to happen when untouched

- `public virtual void Poked(Hand hand)`
  - `hand` - The hand that poked it
  - Virtual function to be overwritten by child classes if they want specific functionality to happen when poked

- `public void Pickup(Hand hand)`
  - `hand` - The hand that picked it up
  - Update's the object's position in the hand that's held and attach the object to the hand

- `public void Drop(Hand hand)`
  - `hand` - The hand that dropped it
  - Copies the velocity of the hand to the object and detaches it from the hand

