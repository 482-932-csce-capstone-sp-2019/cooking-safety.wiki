### General Information

This script is used to track the different states of the Hand. The failures for different hand contaminations happens in this script.

### Variables

- `Material Hands`
  - The material used for the hand object
- `enum State`
  - `{dirty, soaped, clean, gloved, beef, chicken}`
  - Represents the different states of contamination the hands can have
- `State _state`
  - The current state of this object
- `Color glove_color`
  - A yellow color to represent the hands are gloved
- `Color clean_color`
  - A white color to represent the hands are clean
- `Color dirty_color`
  - A grey color to represent the hands are dirty
- `Color soapy_color`
  - A red color to represent the hands are soapy

### Contructors

- `public HandState(bool left)`
  - `left` - If this HandState object represents the left hand
  - Sets the material to the right or left hand and making the state dirty

### Functions

- `public void soap()`
  - Soaps the hand if it isn't gloved
- `public void clean()`
  - Cleans the hand if it is soaped
- `public void dirty()`
  - Makes the hand dirty if it isn't gloved
- `public void glove()`
  - Makes the hand gloved if it is clean
  - Fails the user if their hands aren't clean
- `public void unglove()`
  - If the hand is in the `[gloved, beef, chicken]` state, make the hands dirty
- `public void touch_chicken()`
  - If the hand is in the `beef` state, fail for cross contamination
  - If the hand isn't in the `chicken` or `public void gloved` state, fail for touching meat with bare hands
- `public void touch_beef()`
  - If the hand is in the `chicken` state, fail for cross contamination
  - If the hand isn't in the `beef` or `gloved` state, fail for touching meat with bare hands
- `public void touch_bread()`
  - If the hand isn't in the `beef`, `chicken`, or `gloved` state, fail for touching bread with bare hands
- `public string to_s()`
  - Returns a string representation of the current HandState
