### General Information

This script is used to snap objects together. This is helpful when creating burgers so they stay together.

### Base Class

This script has Interactable as its base class. It overrides the `Touched`, `Untouched`, and `Poked` functions.

### Variables

- `private SnapPoint snapPoint`
  - The SnapPoint for this object
- `private FixedJoint m_joint`
  - The fixed joint for this object
- `public Snapping CurrentSnapping`
  - The other Snapping that this object is snapped to

### Functions

- `public override void Touched(Hand hand)`
  - `hand` - The hand that started touching it
  - Calls `Unsnap` then the base version of this function
- `public override void Untouched(Hand hand)`
  - `hand` - The hand that stopped touching it
  - Calls the base version of this function then `Snap`
- `public override void Poked(Hand hand)`
  - `hand` - The hand that poked it
  - Does nothing, need to override base class function
- `void Snap()`
  - Snaps this object to the nearest snapping to this object's `SnapPoint`
  - Also attaches the fixed joint to the other object's rigidbody
- `void Unsnap()`
  - Unsnaps this object from its `CurrentSnapping`
  - Destroys the fixed joint so both snapping objects can now be moved independently of one another
- `private void Awake()`
  - Sets `snapPoint` for this Snapping
- `public SnapPoint GetSnapPoint()`
  - Gets this object's `snapPoint`
- `private void MoveToSnapPoint()`
  - Moves this object to the location and rotation of `CurrentSnapping`