### General Information

This class is used to store the results of the simulation throughout all the scenes.

### Class Info

This class is a static class. This is done to pass information easily between scenes.

### Variables

- `public static List<KeyValuePair<string, bool>> reasons`
  - The list that holds the result reasons in a key-value pair
    - `string` - the text to be displayed to the user for this reason
    - `bool` - if the reason was a 'Pass'

### Functions

- `public static void Add(string s, bool b)`
  - `s` - The text to be displayed to the user
  - `b` - if the reason was a 'Pass'
  - Adds a reason to the static list
- `public static void Fail(string reason)`
  - `reason` - The text to be displayed to the user
  - Adds a failure to the static list and begins loading the Results scene
- `public static void Fail(string reason, int n)`
  - `reason` - The text to be displayed to the user
  - `n` - Unused, any value here will produce the same result
  - Adds a failure to the static list
- `public static void Pass(string reason)`
  - `reason` - The text to be displayed to the user
  - Adds a success to the static list and begins loading the Results scene
- `public static void Pass(string reason, int n)`
  - `reason` - The text to be displayed to the user
  - `n` - Unused, any value here will produce the same result
  - Adds a success to the static list
