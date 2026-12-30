# Browser Builds

`Tools > Multiplayer Template > Build > Web (WebGL)` builds to `Builds/WebGL` with the settings that static hosts need (gzip with
decompression fallback, template page template, minimal stripping). Upload the folder's contents to GitHub Pages,
itch.io or any static host (HTTPS). To test locally: `python -m http.server 8000` inside `Builds/WebGL` and open
`http://localhost:8000`.

- Hosting from the browser works through Relay (browsers cannot accept direct connections). Direct IP is hidden there.
- The Esc menu has **Copy link**: `https://your.site/?join=CODE` opens the join screen pre-filled.
- The page template (`Editor/WebTemplate`, copied to `Assets/WebGLTemplates/MultiplayerTemplate` by the first web build) keeps the game running (30 updates per second) when the tab is hidden, so a host can switch tabs.
  Use the *MultiplayerTemplate* template: with Unity's own templates browsers freeze hidden tabs.
- URL parameters (same as the command line, without `-mp-`): `?join=CODE`, `?host`, `?autojoin`,
  `?smoketest`, `?profile=name`.
