# Testing

**Test alone with a bot:** start a second instance that plays by itself: `MultiplayerTemplate.exe -mp-join 127.0.0.1:7777
-mp-bot` (browser: `?join=CODE&autojoin&bot`). It walks, jumps, carries, throws, falls and changes style;
`-mp-bot 4` keeps preset 4 and `-mp-bot tour` goes around using everything in the level (good for finding
network bugs in new objects: watch it from the other window). **Measure delay:** add `-mp-probe move` on one instance and
`-mp-probe watch` on the other and read the `[Latency]` lines in the log. **Measure hits:** `-mp-probe target`
on one and `-mp-probe hit` on the other; the attacker logs how long each reaction took to show (`[Hit]`).
**Voices without talking:** `-mp-voice` hums into the microphone and logs what is heard
(`[Voice]`); `-mp-voice real` does it with the real microphone.
**Automated tests:** `Window > General > Test Runner > PlayMode`.

Desktop: `MultiplayerTemplate.exe -mp-join 127.0.0.1:7777 -mp-smoketest` with a host running: the client grabs,
carries and throws a crate and logs `[SmokeTest] ... OK` lines. Online:
`MultiplayerTemplate.exe -mp-backend relay -mp-profile client2 -mp-join <CODE> -mp-smoketest`.
Browser: `index.html?join=<CODE>&smoketest` (results in the browser console).
