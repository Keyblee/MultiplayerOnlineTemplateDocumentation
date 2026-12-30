# Online Play

`SessionManager` has **Direct IP** on desktop. Every `SessionBackendProvider` component on the same GameObject adds one
more (`SessionManager.Backends`, `SetService`, `TrySelectBackend("relay")`). Gameplay code never sees which one is used.
Backends that can list sessions also implement `ISessionBrowser`.

## Online (Unity Relay + Lobby)

1. Link the project to Unity Cloud: `Edit > Project Settings > Services` (pick or create a cloud project).
2. Keep `UnityServicesSessionProvider` on the NetworkManager (the sample scene has it). Optional: fixed Relay region.
3. Desktop players connect to Relay with DTLS over UDP, browser players with secure WebSockets, and both can share a session.
   `Web Sockets On Desktop` (off; or start a build with `-mp-wss`) moves desktop to WebSockets too, for networks that
   block UDP. Avoid it otherwise: Unity Transport 2.7.4 and 2.7.5 lose data on desktop WebSockets when a burst arrives (its TLS
   layer drops the rest of a packet when its 2944-byte buffer is full). The connection then dies without any notice; the
   template leaves with "The connection stalled" after 12 s and connects again. Browsers do not use that layer.
4. Players sign in anonymously. Each editor (including Multiplayer Play Mode clones) and each browser tab gets its own
   profile automatically. For several desktop builds on one PC, start them with `-mp-profile <name>`.
5. Free tier limits apply (Relay/Lobby are billed by usage past the free tier, see the Unity Cloud dashboard).

> After installing Multiplayer Services, **restart the editor** if the package updated Burst: otherwise Relay
> fails with `Burst failed to compile the function pointer SendCallback`.

## Services, data and privacy
What your game contacts, so you can write it in your privacy policy and store page. Nothing is sent with *Direct IP*.

| Service | When | What it gets |
|---|---|---|
| Unity Authentication, Lobby, Relay | hosting or joining *Online* | an anonymous player id, the session name and player names, the network traffic of the game |
| Public STUN server (`DirectTransport > Stun Servers`) | private online sessions between browsers | the player's IP address, to find a direct route |
| The other players | the same sessions, once connected directly | each other's IP address |
| The host and the players nearby (through Relay when *Online*) | voice chat, only after the player pressed the talk key or opened the microphone | the voice, live. Nothing is recorded or stored |

Unity's services have a free tier and are billed to **your** Unity Cloud project beyond it. The template has no analytics, ads
or accounts of its own, and stores settings only on the player's device (`PlayerPrefs`).
