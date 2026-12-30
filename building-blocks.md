# Building Blocks

![Building Blocks](Images/physics.jpg)

## Building blocks

Everything below works for every player, late joiners included, without writing network code. Look at how the sandbox
connects them: most are linked with events in the Inspector (`onStateChanged`: 0 = off, 1 = on).

| To make... | Use |
|---|---|
| something to carry, throw, or carry between two (`Carriers` = 2) | `NetworkGrabbable`, `LootValue` (worth money), `ImpactAudio` |
| a button, switch, lever or console | `SyncedProp`, `PropButton` (remote control for one), `PressurePlate` (stand on it), `HeldToggle` (torch) |
| what they move or switch | `PropMover` (gates, lids, lifts), `StateSwitcher` (lights, glow, objects), `Blinker` |
| doors that swing away from you, lock and fly open when shoved | `SyncedDoor` |
| machines that give things | `PropDispenser` (on each use), `PropSpawner` (keeps a spot stocked) |
| things that break | `Breakable` (hits, throws, blasts), `IHittable` for your own reaction |
| bombs, chain reactions | `Explosive`, `Explosion.Detonate` |
| food and drinks with effects (fast, slow, springy, floaty, big head, dizzy...) | `Consumable`, `PlayerEffects.Apply` |
| tools | `AirBlower`, `HeldNoise`, or any script with `IHeldUsable` |
| seats, sofas, cars (up to 4 people) | `Seat`, `Vehicle` + `VehicleSeat`; `PlayerRide` for your own |
| ways to travel | `PlayerCannon`, `Zipline`, `Ladder`, `Teleporter`, `Conveyor`, `HitZone` (jump pads, hammers), `SyncedMotion` (platforms) |
| areas that change movement (ice, mud, low gravity) | `MovementZone` |
| lose and come back | `PlayerHealth` (falls down, friends help it up), `RespawnZone`, `Checkpoint` |
| goals, hoops, bins | `ScoreZone`, `DepositZone` (sells loot) |
| rules | `RoundObjective`: `QuotaObjective`, `ScoreObjective`, `ReachZoneObjective`, `SurviveObjective` and `PowerObjective` (Samples) |
| sounds and particles in one line | `TemplateAudio.Play(Sfx.Pop, position)`, `TemplateFx.Play(Fx.Confetti, position)` |

`NetworkSpawner.Spawn(prefab, position, rotation)` spawns from any machine; prefabs must be in
`Samples/Prefabs/TemplateNetworkPrefabs.asset` (*Make Prop From Selection* adds them, also for prefabs that already have
a NetworkObject). Sounds live in `Samples/Settings/SoundBank.asset`: drop in your own clips; anything missing falls back
to a synthesised sound. `TemplateAudio` keeps chaos listenable: each sound has a range, a shortest gap and a maximum
number of voices (`RuleOf`), and never repeats the same take twice in a row.

**Levels from code:** the sample is built by editor scripts, and you can use the same tools in yours: `BuildKit` (walls, models,
materials, lamps, signs, grabbable objects), `SceneKit` (`NewScene`, `Save`: a scene where online play works) and `PropLibrary.Get`
(any sample prefab). `Editor/SandboxBuilder.cs` is a long example.

**Several modes in one scene:** put more than one objective next to the `GameFlowManager`; the host picks in the Esc menu.

## Make any object grabbable by hand

*Make Prop From Selection* does this for you: Rigidbody + NetworkObject + `PredictedTransform` (a NetworkTransform, **Authority Mode = Owner**) + NetworkRigidbody + `NetworkGrabbable`
(+ `LootValue` to give it a value, + `ImpactAudio` for hit sounds). Register the prefab in
`Samples/Prefabs/TemplateNetworkPrefabs.asset` (or your own NetworkPrefabsList) and, for loot, in the `LootSpawner`.
