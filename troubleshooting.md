# Troubleshooting

## If something goes wrong

| What you see | What to do |
|---|---|
| Scripts of the template are missing or the menus don't appear | A required package is missing: `Tools > Multiplayer Template > Setup` |
| Everything is pink | No URP asset is active: `Project Settings > Graphics` |
| No reaction to keys or mouse | `Project Settings > Player > Active Input Handling` must be *Input System Package* or *Both*; restart the editor |
| *Unity Cloud project not linked* when hosting | Link the project: `Project Settings > Services` |
| `Burst failed to compile the function pointer SendCallback` | Restart the editor: Burst was updated while it was open |
| A friend cannot join, or is thrown out at once | Everybody needs the same build. New network prefabs or a different tick rate count as another version |
| An object moves for the host only | Its prefab is not in the network prefab list, or it lacks `NetworkObject`: use *Make Prop From Selection* |
| The browser stays at *Loading* | Open it over `http://` or `https://`, not by double-clicking `index.html` |
| It runs slowly in the browser | *Settings > Shadows and glow* off; build without *Development Build* |
| Sounds don't start in the browser | Browsers wait for the first click on the page |
| Nobody hears me | The player list says what the microphone does. Not allowed: the lock symbol in the address bar of the browser, or *Privacy > Microphone* in Windows |

## Known limits (by design, for now)

- Voices are for talking, not for music: 16 kHz, 4 bits per sample. Players who use loudspeakers next to an open microphone echo on
  desktop (browsers remove it): that is one reason why *Hold T* is the default.
- Direct connections need networks that allow them. Some company, school and mobile networks don't: those pairs stay on the relay.
- Predicted hits are a good guess, not a promise: if the other player jumped away at the last moment on their own screen,
  you see them take the hit and slide back.
- Moving hazards (`HitZone`) are not predicted for other players: you see them react about one ping late.
- No host migration: when the host leaves, the game stops for everyone. Friends wait and come back by themselves when the host
  opens it again (*Reconnect Seconds* on the `SessionManager`); what the game remembers between sessions is up to you.
- No Steam backend and no dedicated server build. A backend can be added with your own `SessionBackendProvider`.
- The host is trusted: this is made for playing with friends, not for competitive games that need protection against cheating.
- Mobile browsers are not supported (mouse + keyboard game).

## Support

Questions, problems and ideas: https://github.com/Keyblee/MultiplayerOnlineTemplateDocumentation/issues. Please add your Unity version and what the
Console says.
