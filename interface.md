# Menus and HUD

The sample UI only uses public APIs: `SessionManager` (`Host`, `Join`, `JoinById`, `Leave`, `State`, `LastError`,
`JoinCode`, `Browser.QuerySessionsAsync`), `GameFlowManager` (`Phase`, `TimeRemaining`, `RequestStartRound`),
`PlayerIdentity.All`, `PlayerInteractor.CurrentPrompt` and `TemplateSettings`. Restyle it by editing
`TemplateUI.uss` (colors and fonts are variables at the top, everything else is borders) or put your own style sheet in
`TemplateUI > Style Sheet`; `TemplateUI_Dark.uss` is an example of that. *Logo* takes the picture of your game's name. Or replace it entirely. Set `TemplateInput.ExternalCursorControl`
when your UI manages the mouse cursor.

**A page of your own in the pause menu** (house rules, a map, a shop...) needs no changes in the sample UI:
```csharp
var page = new PausePage { Title = "House rules" };
page.Build = card => card.Add(TemplateUI.MenuButton($"Lives: {lives}", () => { lives++; ui.RefreshPage(page); }));
TemplateUI.Pages.Add(page);   // a button in the menu
ui.OpenPage(page);              // or straight from the game, e.g. from a board's Interact
```
