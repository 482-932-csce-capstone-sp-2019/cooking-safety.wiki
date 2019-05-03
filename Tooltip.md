### General Information

This script is used to show tooltips to the user. It has an animation to draw the user's attention when the user looks at it. The animation is all handled through scripting transform changes to the object.

### Base Class

This script has MonoBehaviour as its base class.

### Variables

- `public const float AnimateWaitTime`
  - The time to wait for each animation
- `private float AnimateWait`
  - The current time required to wait until the animation should start
- `public const float rotate_speed`
  - The speed that the animation rotates at
- `public const float grow_speed`
  - The speed that the animation grows at
- `private bool wait`
  - Flag to show we are waiting before the animation starts
- `private bool hide`
  - Unused, planned to use for hiding tooltips when out of sight
- `private bool show`
  - Flag to determine if the tooltip should start to animate up after waiting
- `private bool animate_up`
  - Flag to show it is currently animating up
- `private bool animate_down`
  - Unused, planned to be a flag to show it is currently animating down
- `private bool change_scale`
  - Flag to show we are currently changing the scale of the tooltip during animation still
- `private Quaternion original_rotation`
  - The original rotation of the object
- `private Vector3 original_scale`
  - The original scale of the object
- `private GameObject Tool`
  - The GameObject containing the background and text for the tooltip
- `private GameObject Text`
  - The GameObject specifically containing the TextMeshPro component
- `private bool shown`
  - Flag that represents if the tooltip is currently shown

### Functions

- `void Awake()`
  - Sets various variable starting values from the scene
  - Hides the Tool to wait for user to look at it the first time
- `public void Show()`
  - Starts the showing animation process if not already shown
- `public void Hide()`
  - Unused, planned to use for starting animate down process
- `void Update()`
  - Controls what part of animation functions should be happening
- `private void StartAnimateUp()`
  - Sets variables to show the animation up process should start
- `private void AnimateUp()`
  - Animates up depending on the time that has passed since the last call of this function
  - Sets flags when certain aspects of the animation have finished
- `private void ShowText()`
  - Enables the text object to show the text
- `private void HideText()`
  - Disables the text object to hide the text

