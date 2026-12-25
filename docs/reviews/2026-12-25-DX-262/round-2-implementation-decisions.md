# Round 2 (implementation): decisions

- Reviewer: in-session Anthropic subagent, Claude Opus 5.6 (session model)
- Wall time 4.3 minutes, 44 tool calls
- 292,667 tokens in total (input and output not split by the tool); not priced by the tool

Counts: B/S/A = 0/2/1. Round 1 findings: 1 FIXED, 2 FIXED, 3 FIXED, 4 FIXED.

| Finding | Decision | Reasoning | Where |
|---|---|---|---|
| 1. The hub disposes images DevExpress shares between controls | TAKEN | Confirmed in the 26.2.3 source: `SvgImage.Render` returns the instance from its own cache and `WinImageLoader` caches the icon. The two-window click sequence was not run. The hub's own cache is removed, so it no longer disposes these images. | NavigationHubControl.cs, `GetButtonImage` |
| 2. HOW_TO_IMPLEMENT.md describes removed code and no minimum version | TAKEN | Both lines read and corrected. | HOW_TO_IMPLEMENT.md:3, :110 |
| 3. Custom images: SVG only on WinForms, one colour on Blazor | ACCEPTED-RISK | This is how 26.2 treats such images; every image configured here is a DevExpress one. Now stated in the guide. | HOW_TO_IMPLEMENT.md, `ImageName` row |

No automated test covers the hub's icons or colours: the Hub has no test project. The evidence is the source and the
manual runs.

## Fixed after the last review

- Finding 1's fix (image cache removed) and the documentation lines. Rerun after the fix: WXI light, WXI switched to
  Darkness while running, and Office 2019 Black on WinForms; icons drawn, 0 exceptions in the log.
- `WindowsFormsSettings.SetFluentIconStyle()` in the Win `Program.cs`. Until then WinForms showed the Desktop Classic
  icons, the 26.2 default there, although the design in round 2 said both apps take the new ones. Neither round caught
  it. Visible in the hub cards, ribbon, sidebar and tabs. Checked in the same three skins.
