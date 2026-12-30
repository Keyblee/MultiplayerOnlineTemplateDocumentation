# Your First Game

## Start your next game

`Tools > Multiplayer Template > New Game...`: give it a name and press *Create*. You get `Assets/Games/<Name>/` with

- a **scene** where the menu, online play, players, cameras and the spawn menu already work (an empty floor, a copy of
  the town, or a copy of the realistic facility), and
- a **rules script**, already connected and playable: press the button enough times before the time runs out. Change it
  into your idea: `RoundStarted`, `RoundUpdate`, `IsComplete`, `IsFailed` and the text shown in the HUD.

Then, to prototype quickly:

- Press **Q** while playing to spawn any prop and **X** to remove what you look at. No editor work needed to try an idea.
- Drag prefabs from `Samples/Prefabs`: `Props` (things to carry), `Machines` (cars, doors, cannon, vending machine...),
  `Scenery` (420 models with colliders: buildings, roads, furniture, food, dungeon, nature).
- `Tools > Multiplayer Template > Make Prop From Selection` turns any model or scene object into something players can grab and
  throw online: colliders, weight, sounds, network setup, prefab, and an entry in the spawn menu.
- Put a **finished** game on its own: turn off *Sandbox* on the `NetworkSpawner` (no more Q / X for players).

## Tutorial: a game mode in ten minutes

The goal: carry crates into a corner before the time runs out, and somebody has to stay there guarding them.

1. `Tools > Multiplayer Template > New Game...`, name it *Crate Guard*, press *Create*, then *Play* > *Host game* > **Enter**. You already
   have a game: press the red button ten times.
2. In the scene, add an empty object called *Corner* with a **Box Collider** (*Is Trigger* on, size 4 x 3 x 4).
3. Open `Assets/Games/CrateGuard/CrateGuardRules.cs`, add these fields under `button`:
   ```csharp
   [SerializeField] BoxCollider corner;
   [SerializeField] NetworkObject crate;   // Samples/Prefabs/Props/Crate
   readonly System.Collections.Generic.List<NetworkObject> _crates = new();
   ```
4. Spawn some crates when a round starts. Add this at the end of `RoundStarted`:
   ```csharp
   for (int i = 0; i < _target.Value; i++)
       _crates.Add(NetworkSpawner.Spawn(crate, new Vector3(Random.Range(-6f, 6f), 1f + i, Random.Range(-6f, 6f)), Quaternion.identity));
   ```
   and remove them in `RoundEnded`:
   ```csharp
   foreach (var c in _crates) if (c != null && c.IsSpawned) c.Despawn();
   _crates.Clear();
   ```
   (`using SebastianEscobar.MultiplayerTemplate.Core.Spawning;` at the top.) It runs on the server and every player sees them.
5. Count them while it runs. Fill in `RoundUpdate`:
   ```csharp
   int crates = 0;
   bool guarded = false;
   foreach (var hit in Physics.OverlapBox(corner.bounds.center, corner.bounds.extents))
   {
       if (hit.GetComponentInParent<SebastianEscobar.MultiplayerTemplate.Player.PlayerController>() != null) guarded = true;
       else if (hit.GetComponentInParent<NetworkGrabbable>() is { IsHeld: false }) crates++;
   }
   _points.Value = guarded ? crates : 0;
   ```
6. Back in Unity, drag *Corner* and the *Crate* prefab into the new slots on the *GameFlow* object, and change the texts there.
7. Test with a second player (Multiplayer Play Mode) and tune `target`, `extraPerRound` and *Duration*.

What to remember: **rules run on the server**, what everybody must see lives in a `NetworkVariable`, and `Describe` turns it into
the line under the timer.
