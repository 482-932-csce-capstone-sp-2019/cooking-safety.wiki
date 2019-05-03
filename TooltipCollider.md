### General Information

This script is used to act as the trigger for when ToolTips are looked at. We implemented this script by attaching an object to the headset with this script and a trigger collider.

### Base Class

This script has MonoBehaviour as its base class.

### Functions

- `public void OnTriggerEnter(Collider collider)`
  - `other` - The collider that entered this object's collider
  - Shows the tooltip when it enters this collider
- `public void OnTriggerExit(Collider collider)`
  - `other` - The collider that entered this object's collider
  - Hides the tooltip when it exits this collider
  - NOTE: Functionality for hiding tooltips is currently not implemented fully