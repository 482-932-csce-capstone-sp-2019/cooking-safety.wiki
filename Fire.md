### General Information

This script is used to control the Fire in the scene. It handles the visual effects of the fire as well as the failure condition when it isn't put out fast enough.

### Base Class

This script has MonoBehaviour as its base class.

### Variables

- `ParticleSystem m_System`
  - The particle system attached to our game object representing the fire
- `ParticleSystem.Particle[] m_Particles`
  - The particles within our particle system
- `private float extinguished`
  - A float to represent the current state of the fire being extinguished
- `public float extinguishing`
  - A float to represent the rate of extinguishing the fire
- `private bool extinguish_change`
  - Flag to recognize when the fire is being extinguished
- `private float fail_time`
  - A float set to the time when the user fails to put out the fire in a reasonable amount of time
- `public bool failed`
  - Flag to make sure we only fail once (without this flag, we add multiple failures due to the time it takes for a new scene to load)

### Functions

- `public void Extinguished()`
  - This function is called by the `Extinguisher` script when it is putting out the fire
- `public void OnEnable()`
  - This function sets our fail time for the fire when it is Enabled
- `void Update()`
  - Checks to see if the fire has been fully entiguished
    - If so, stop the particle system and disable this game object
  - Checks to see if the user failed to put out the fire in time
- `private void LateUpdate()`
  - Makes changes to `m_System` and `m_Particles` depending on the fire's current extinguished amount
- `void InitializeIfNeeded()`
  - Initializes `m_System` and `m_Particles` if they haven't been already
