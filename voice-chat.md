# Voice Chat

`PlayerVoice` on the player prefab does everything: it records, sends and plays. *Range* is how far a voice carries, *Near* where it is
at full volume, *Behind Walls* what is left of it when something solid (no rigidbody) is in between.
```csharp
PlayerVoice.Radio = (speaker, listener) => SameTeam(speaker, listener);      // on every machine: heard from anywhere, sounds like a radio
PlayerVoice.Spoke += (who, loudness) => monster.Hear(who.Mouth, loudness);   // host only, 25 times per second while somebody talks
PlayerVoice.ForcedMode = VoiceMode.Off;                                      // your game decides instead of the player's options
```

- The default is *Hold T to talk*. The microphone opens with the first press, and the browser asks for permission then. Browsers allow
  microphones only on `https://` pages and on `localhost`. In a frame (itch.io), the page around it has to allow it: `allow="microphone"`.
- macOS builds need a text in `Player Settings > Other Settings > Microphone Usage Description`.
- To replace the codec or the microphone, only `VoiceCodec` and `VoiceMicrophone` matter; `VoiceMicrophone.Fake` feeds samples from code.
