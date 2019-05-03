### General Information

This script is used to represent the point that other Snapping objects can Snap to.

### Base Class

This script has MonoBehaviour as its base class.

### Variables

- `private Snapping parentSnapping`
  - The Snapping object for this SnapPoint
- `private bool highlightingEnabled`
  - Flag for drawing the highlighted zone when snapping to this point is possible
- `public List<Snapping> CurrentSnappings`
  - The other Snappings that are can see this snap point from their snap point
- `private List<Snapping> InTrigger`
  - The Snappings that are in this object's collider
  - Used for drawing the highlighted zone

### Functions

- `private void Awake()`
  - Sets `parentSnapping`
- `private void OnTriggerEnter(Collider other)`
  - `other` - The collider that entered this object's collider
  - Adds Snappings that are in this collider to our lists for tracking purposes
- `private void OnTriggerExit(Collider other)`
  - `other` - The collider that entered this object's collider
  - Removes Snappings that left this collider from our lists for tracking purposes
- `public Snapping GetNearestSnapping()`
  - Finds the nearest snapping to this object
- `public void DisableHighlighting()`
  - Calls `HideSnapHighlight()` and sets the flag to false

- `public void EnableHighlighting()`
  - Calls `ShowSnapHighlight()` and sets the flag to true
- `private void HideSnapHighlight()`
  - Disables the child object which renders the highlighting
- `private void ShowSnapHighlight()`
  - Enables the child object which renders the highlighting