# Playful and Realistic

![Playful and Realistic](Images/facility.jpg)

| | Playful | Realistic |
|---|---|---|
| Open | `Open Scene > Sandbox` or `Starter` | `Open Scene > Facility (realistic)` |
| Player prefab (`Samples/Prefabs`) | `TemplatePlayer` | `RealisticPlayer` |
| Characters | `Samples/Characters/CharacterSet` | `Samples/Characters/Realistic/RealisticCharacterSet` |
| Movement | three styles, 4 cameras, shoving, going limp, emotes | walk 2.3 m/s, run 4.8 m/s, low jump, first person or over the shoulder; no shoving or going limp |
| Grab | both hands, charged throws | small things in the right hand, big ones in both; a short toss |
| Interface (`Samples/UI`) | `TemplateUI.uss` | `TemplateUI_Dark.uss` |

**Start a serious game:** `New Game...` with *Level* = *Copy of the facility (realistic)*. To change a scene of yours instead: put
`RealisticPlayer` in *Player Prefab* of the NetworkManager, the realistic character set in *Characters* of the menu, and
`TemplateUI_Dark` in *Style Sheet* of `TemplateUI`. Everything else (sessions, props, rides, rounds, voices) is the same.

What makes the difference, all in the Inspector of the player prefab:

- `PlayerInteractor > Grab Style`: *Playful* or *Realistic*. *Right Hand* is where the hand is, seen from the eyes; *One Hand Limit* the
  size and weight up to which one hand is enough; *Toss Speed* how fast things leave.
- `PlayerCameraRig`: *Step Height*, *Step Length*, *Strafe Tilt* and *Landing Dip* move the view with the body. Players can turn
  that off in the settings (*Camera movement*), which matters to people who get motion sick.
- `PlayerController`: *Horseplay* (shoving and going limp) and *Cameras* (the ones the player may use).

**The game mode of the facility, *Blackout*** (`PowerObjective`): find three power cells, put them into the panel of the generator room,
and leave together once the light is back and the security door has opened. It shows how to lead a team from one goal to
the next, how to switch between two versions of a level (*with* and *without* power), and how to open an exit at the end.
