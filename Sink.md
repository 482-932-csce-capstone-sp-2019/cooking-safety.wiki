### General Information

This script is used to handle the functionality of the sink in the kitchen.

### Base Class

This script has Interactable as its base class. It overrides the `Touched`, `Untouched`, and `Poked` functions.

### Variables

- `ParticleSystem water`
  - The particle system for the water coming out of the faucet
- `private bool isRunning`
  - Flag to see if the sink is currently on
- `public List<Thermometer> Thermometers`
  - A list to track the thermometers in the sink's collider
- `public List<Hand> Hands`
  - A list to track the hands in the sink's collider

### Functions

- `void Awake()`
  - Sets the `water` variable and stops the particle system from running
- `void Update()`
  - If the sink is running, clean the hands and thermometers in our stored lists
- `public void OnTriggerEnter(Collider other)`
  - `other` - The collider that entered this object's collider
  - If `other` belongs to a hand or thermometer, add it to the appropriate list
- `public void OnTriggerExit(Collider other)`
  - `other` - The collider that entered this object's collider
  - If `other` belongs to a hand or thermometer, remove it from the appropriate list
- `public override void Touched(Hand hand)`
  - `hand` - The hand that started touching it
  - Does nothing, but need to override from base class
- `public override void Untouched(Hand hand)`
  - `hand` - The hand that stopped touching it
  - Does nothing, but need to override from base class
- `public override void Poked(Hand hand)`
  - `hand` - The hand that poked it
  - Calls `ToggleFaucet`
- `private void ToggleFaucet()`
  - Turns the sink on or off depending on its current state shown in `isRunning`