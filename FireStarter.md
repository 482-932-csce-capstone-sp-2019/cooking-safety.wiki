### General Information

This script is used to start the fire randomly within a specified range of time.

### Base Class

This script has MonoBehaviour as its base class.

### Variables

- `private Fire fire`
  - The associated `Fire` object to start
- `private float start_time`
  - The calculated time for the fire to start
- `private bool started`
  - A flag to tell if the fire has been started so it is only started once

### Functions

- `void Awake()`
  - Initialize our values and generate the random time to start the fire
- `void Update()`
  - Check to see if it is time to start the fire
- `private void start_fire()`
  - Enables the `Fire`'s game object and sets the flag to true so it can only be started once
