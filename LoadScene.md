### General Information

This script is used to allow other scripts to load new scenes. An object in the scene should have this script

### Base Class

This script has MonoBehaviour as its base class.

### Variables

- `private bool load_scene`
  - Flag to make sure the scene is only loaded once
- `private int scene`
  - The scene number to load, this is determined by the project build settings

### Functions

- `public bool Load()`
  - Loads the the scene specified in the editor using `LoadNewScene`
  - Checks to see if this script is already loading the scene before calling `LoadNewScene`
- `IEnumerator LoadNewScene()`
  - Loads a new scene asynchronously
  - Intended to be started as a Coroutine so the game doesn't freeze for the user
