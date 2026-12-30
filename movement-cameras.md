# Movement and Cameras

Pick a combination in the main menu, in the Esc menu or with V / B. Any movement works with any camera:

| Movement (`PlayerMotor`) | Feel |
|---|---|
| **Classic** (`ClassicMotor`) | CharacterController. Crisp, no physics on the player |
| **Physics** (`PhysicsMotor`) | Rigidbody on a spring: momentum, gets pushed by props, players and platforms |
| **Wobbly** (`PhysicsMotor` + *wobbly*) | Slippery, leans into every move, falls over when hit |

Cameras (`PlayerCameraRig`): **first person**, **over the shoulder** (strafing), **free orbit** (the body turns where it
walks) and **top-down**. The ready-made combinations are in `PlayerStyle.Presets`.

**Lock your game to one style:** on the `TemplatePlayer` prefab set *Default Movement* and *Default Camera* in
`PlayerController` and turn off *Allow Switching*. You can then delete the motors you don't use.
**Your own movement:** extend `PlayerMotor` (Activate, Deactivate, Tick, AddVelocity, Teleport), add a value to
`MovementMode` and put the component on the player. Networking, animation and cameras keep working.

The **playground** (east gate of the sandbox town) has slopes, stairs, moving platforms, jump pads, a sweeper and beach
balls to compare styles. Platforms and hazards (`SyncedMotion`, `HitZone`) follow the network clock: same position on
every machine without sending anything.
