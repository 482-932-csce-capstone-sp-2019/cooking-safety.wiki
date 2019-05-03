### General Information

This script is used to track objects that are cookable.

### Base Class

This script has MonoBehaviour as its base class.

### Variables

- `public float core_temp`
  - This is what tracks our object's current temperature
- `private float start_temp`
  - Start temp initialized in `Start()` to use for color lerping
- `public bool on_griddle`
  - Flag to tell if the object is on a griddle that is turned on
- `private Color startColor`
  - The color that the object starts as
- `private Color endColor`
  - The color that the object will end at when done cooking
- `public int goalTemp`
  - The end temperature you want this object to reach
- `Material mat`
  - The material of this object
  - Used to get our start and end colors

### Functions

- `void Start()`
  - Initializes values of `start_temp`, `mat`, `startColor`, and `endColor`
- `void Update()`
  - Updates the object's color and temperature if the object is on a hot griddle
