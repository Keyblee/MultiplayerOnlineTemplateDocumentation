# Getting Started

![Getting Started](Images/menu.jpg)

## Install

1. Create a project with **Unity 6 (6000.0 or newer 6000.0.x)** and the *Universal 3D* (URP) template.
2. Import the package and accept the package dependencies Unity offers to install.
3. `Tools > Multiplayer Template > Setup` opens on its own if something is still missing. It lists each package with a button that shows
   it in the Package Manager, where you install it.

   | Package | Needed for |
   |---|---|
   | Netcode for GameObjects 2.14.0 | everything (required) |
   | Input System 1.14.2 | everything (required) |
   | Universal Render Pipeline 17.0 | the look of the sample (required) |
   | Multiplayer Services 2.6.0 | online play with join codes (optional) |
   | Multiplayer Play Mode 1.6.3 | several players in one editor (optional) |
4. Press *Fix project settings* in the same window (Input System on, Run In Background, sample scene in the build list), and
   restart the editor if Unity asks for it.
5. For online play, link the project to Unity Cloud: see [Online Play](online.md). Direct IP works without it.

## Quick start

1. `Tools > Multiplayer Template > Open Scene > Sandbox` (or `Facility (realistic)`) and press Play: the main menu appears. *Play alone*
   starts at once.
2. To test with two players in the editor: `Window > Multiplayer > Multiplayer Play Mode`, activate **Player 2**.
3. **Online** (default): *Host game*, then on Player 2 *Join with code* (the code is in the top-right corner and in the
   Esc menu). Tick *Public* when hosting to see the game under *Browse public games*.
4. **Direct IP**: switch the tab to *Direct IP*, host, then join `127.0.0.1:7777`.
5. Lobby: the host presses **Enter** (or *Start round* in the Esc menu, where the game mode can be changed too).

Controls: WASD move, Shift sprint, C sneak (ducks under tables), Space jump, E grab / drop / use, hold left click to charge a throw, right click use what
you hold (eat, blow, light the fuse) or sit on a chair, F shove, R go limp, 1-3 emotes, Q spawn menu, X remove, V next
camera, B next movement, T talk (voice chat), mouse wheel zoom (third person / top-down), Esc menu.
In a car: WASD drive, Space handbrake, left click horn, right click lights or siren, E get out.

`Tools > Multiplayer Template > Template > Rebuild Sample` regenerates every sample asset from code (prefabs, materials, icons,
scenes). It overwrites the files under `Samples`; your own scenes, prefabs and spawn menu entries stay.
