# Network Delay

Other players are always seen slightly in the past: their network latency plus a small buffer that hides jitter. The
`NetworkFeel` component next to the NetworkManager controls that buffer (tick rate, interpolation, smoothing) in one place.
Your own player always reacts at once. The player list shows everyone's ping.

**Browsers connect directly.** A relay server is always a detour: from parts of South America the nearest one and back takes 140 ms even
if your friend lives next door. `DirectTransport` (on the NetworkManager, in place of Unity Transport) starts every session through
Relay as usual and then tries to open a WebRTC connection between each client and the host. If it opens, their traffic
moves there; if it doesn't, or it breaks later, Relay carries on and no message is lost. The player list shows *direct*.

- Only between browsers. Desktop players use Relay; to give them direct connections too, implement `IDirectLink` and set
  `DirectTransport.LinkFactory`.
- **Privacy:** players connected directly can find out each other's IP address, and their browsers ask a public STUN server for
  their own address (`Stun Servers`; no game data goes there). So it is only used in private sessions unless you
  tick *Also In Public Sessions*, and players can turn it off in Settings. Mention it in your game's privacy policy.
- `?direct=0` turns it off for a test, `?directbreak=15` cuts the connection after 15 s to see the way back.

**Hits don't wait for the network.** Every player decides on its own machine what happens to it, so without help you would
throw a crate at a friend and see them react 200-300 ms after the impact. Instead, the machine that causes something
shows the result immediately and corrects it when the real answer arrives:

| What | How |
|---|---|
| Shoves, thrown props, cars, blasts hitting another player | `PlayerController.Hit` (or `PredictHit`) runs a small copy of their motor (`HitPrediction`): knock-back, falling over, walls. Then it melts into the real motion while they still move |
| Kicking, shoving or bumping props, chain reactions | `NetworkGrabbable` simulates the prop here before the server hands it over (`PredictedTransform`) |
| Grabbing | The object comes to your hand at once; you lose it again only if somebody else was faster |
| Doors, switches, buttons, breakable things | Change on your screen when you touch them |

In your own code, call `player.Hit(speedChange)` from the machine that caused the hit and you get all of this for free.
Subscribe to `PlayerController.Struck` for sounds and effects: it is raised once per hit on every machine, early on the one that
caused it. To see the difference, untick `NetworkFeel > Predict` or start with `-mp-predict 0`.

**Keep a frame rate limit.** `NetworkFeel > Max Frame Rate` (240) only applies on desktop and only if your game has not set
`Application.targetFrameRate`. With no limit, simple scenes reach thousands of frames per second: wasted power, and other
players look less smooth.
