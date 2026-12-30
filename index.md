# Multiplayer Online Template

A complete online co-op base for 1 to 4 players in Unity 6: press Play, host a game, send the code to a friend. From there you
change it into your own game.

## Try it

- **[Playful demo](demo/)**: a small town full of things to grab, throw, drive and blow up.
- **[Realistic demo](demo/realistic/)**: a facility without power. Find three power cells and get out together.

Both run in the browser on a computer with mouse and keyboard. *Play alone* starts at once; *Host game* gives you a link for a friend.

## What you get

| | |
|---|---|
| **Online play** | Host and join by code, link, public list or IP address; reconnects by itself. Desktop and browser players in the same session |
| **Players** | Three movement styles, four cameras, nine characters with hand and head IK, ragdolls |
| **Physics objects** | Carry, throw, eat, light, break, drive: more than 100 networked props and machines, and one click to make your own |
| **Little delay to notice** | Hits, shoves and grabs show at once on the screen of whoever makes them |
| **Rounds** | Lobby, timer, results, five example game modes and a wizard that writes the start of yours |
| **Voice chat** | Louder when close, quieter behind walls, radios |
| **Menus and HUD** | UI Toolkit, in a playful and in a dark style |
| **Tools** | Windows and Web builds in one click, a bot that plays, automated tests |

## Playful or serious

The same scripts drive two very different games. One has cartoon characters who throw each other around. The other has people in work
clothes, a camera that walks, and hands that hold one thing at a time. [What makes the difference](two-looks.md) is a handful of
settings in the Inspector.

## Pages

- [Getting started](getting-started.md): install it, play it, invite a second player.
- [Playful and realistic](two-looks.md): choose a look for your game.
- [Your first game](new-game.md): the wizard, and a game mode in ten minutes.
- [Building blocks](building-blocks.md): which component to use for what.
- [Movement and cameras](movement-cameras.md), [characters](characters.md), [menus and HUD](interface.md), [voice chat](voice-chat.md)
- [Online play](online.md): Unity Relay and Lobby, what they receive, privacy.
- [Network delay](network-feel.md), [browser builds](web-builds.md), [testing](testing.md)
- [Classes and modules](scripting-api.md), [troubleshooting](troubleshooting.md), [changelog](changelog.md)

## Requirements

Unity 6 (6000.0), Universal Render Pipeline 17, Netcode for GameObjects 2.14 and Input System 1.14. Online play with codes needs Multiplayer
Services 2.6 and a Unity Cloud project of your own (it has a free tier; beyond it, Unity bills your project).

Not included: host migration, a Steam backend, dedicated servers, touch controls.
