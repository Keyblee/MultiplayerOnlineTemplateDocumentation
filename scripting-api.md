# Classes and Modules

## What's included

| Feature | Where |
|---|---|
| Host / join / leave / come back by itself, 4-player cap, connection approval, spawn points | `SessionManager` |
| Swappable backends: Direct IP (LAN) and Unity Relay + Lobby (join codes, public list) | `ISessionService`, `SessionBackendProvider` |
| Browser builds: Relay over WebSockets, invite links, per-tab players | `UnityServicesSessionService`, `WebBridge`, `LaunchArgs` |
| Owner-authoritative player, 3 movement styles, 4 cameras, swappable live; a playful and a realistic setup | `PlayerController`, `PlayerMotor`, `PlayerCameraRig`, `PlayerStyle` |
| Humanoid characters, locomotion blend tree, hand / head IK, character picker | `PlayerCharacter`, `CharacterModel`, `CharacterSet`, `PlayerAnimation` |
| Ragdolls, shoving, knockback from flying props, shown without network delay | `PlayerRagdoll`, `PlayerController.Hit`, `HitPrediction` |
| Moving platforms, jump pads, hazards without network traffic | `SyncedMotion`, `HitZone` |
| Grab / carry / throw any rigidbody with ownership hand-off, weight; charged throws, or one hand and a short toss | `NetworkGrabbable`, `PlayerInteractor` |
| Doors, buttons, plates, dispensers, breakables, explosives, food, tools | `Runtime/Interaction`, `Runtime/Player/Items` |
| Cars, seats, cannon, ziplines, ladders, portals, conveyors, movement zones | `Runtime/Player/Rides`, `Runtime/Player/World` |
| Spawn props from any client, spawn menu with icons | `NetworkSpawner`, `PropCatalog` |
| Health, falling down and being helped up by friends | `PlayerHealth` |
| Round loop Lobby → Loading → Round → Results with selectable game modes | `GameFlowManager`, `RoundObjective` |
| Loot with values, loot spawner, deposit / sell zone | `LootValue`, `LootSpawner`, `DepositZone` |
| Player names synced, colors, nameplates, ping, join/leave toasts | `PlayerIdentity` |
| Voice chat by distance with walls, radios, mute, open microphone or push to talk; desktop and browser | `PlayerVoice`, `VoiceMicrophone`, `VoiceCodec` |
| Recorded sounds with several takes each, loops, particle effects | `TemplateAudio`, `SoundBank`, `ImpactAudio`, `TemplateFx` |
| 14 tiling textures with normal maps, 460 models, 9 characters (CC0 or made for this template) | `Samples/Textures`, `Samples/Models` |
| Settings saved per player: sensitivity, FOV, volume, invert Y, shadows (off = faster) | `TemplateSettings` |
| Complete menu + HUD in UI Toolkit (main menu, host, join, browser, settings, pause, invite, kick) | `Samples/Scripts/UI`, `Samples/UI/TemplateUI.uss`, `TemplateUI_Dark.uss` |

## Modules (one assembly each)

| Folder | Assembly | What |
|---|---|---|
| `Runtime/Core` | SebastianEscobar.MultiplayerTemplate.Core | Sessions, network feel, spawning, input, settings, audio, platform helpers (`LaunchArgs`, `WebBridge` + jslib) |
| `Runtime/Services/UnityServices` | SebastianEscobar.MultiplayerTemplate.UnityServices | Relay + Lobby backend through Multiplayer Services. Only compiles when `com.unity.services.multiplayer` is installed |
| `Runtime/Interaction` | SebastianEscobar.MultiplayerTemplate.Interaction | Props, doors, buttons, plates, dispensers, breakables, score zones, `PlayerInteractor`, `IInteractable`, `IHeldUsable`, `IHittable` |
| `Runtime/Player` | SebastianEscobar.MultiplayerTemplate.Player | Player, `Movement/`, `Camera/`, `Character/`, `Rides/`, `Items/`, `World/`, `Voice/`, health, identity, audio |
| `Runtime/GameFlow` | SebastianEscobar.MultiplayerTemplate.GameFlow | `GameFlowManager`, objectives, `LootSpawner`, `DepositZone` |
| `Samples` | SebastianEscobar.MultiplayerTemplate.Samples | UI (menu, HUD, spawn menu), survival and blackout modes, menu camera, command-line / URL launcher, test bot |
| `Editor` | SebastianEscobar.MultiplayerTemplate.Editor | New Game wizard, prop and character makers, sample builder, one-click builds, package export |
| `Editor/Setup` | SebastianEscobar.MultiplayerTemplate.Setup | Dependency check and project settings, no references so it always compiles |
| `Tests/PlayMode` | SebastianEscobar.MultiplayerTemplate.Tests.PlayMode | A virtual player tries every movement style, prop, machine and game mode |
