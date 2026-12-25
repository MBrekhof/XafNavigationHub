REVIEW ONLY. Do not change files, do not run state-changing git, do not start processes or builds. Never open
appsettings.Development.json or appsettings.Local.json. Web search is not needed.

# What is reviewed

The upgrade of two repos from DevExpress 26.1 to 26.2.3 (XAF, .NET 10, EF Core 10, Blazor Server and WinForms):

- C:\Projects\XafRoleChooser, commit 31a1f1d (`git show 31a1f1d`): packages and docs only, no code.
- C:\Projects\XafNavigationHub, branch rolechooser, uncommitted (`git diff HEAD`). Code changes:
  - XafNavigationHub/XafNavigationHub.Module/Controllers/NavigationHubController.cs
  - XafNavigationHub/XafNavigationHub.Blazor.Server/Editors/NavigationHubComponent.razor
  - XafNavigationHub/XafNavigationHub.Win/Editors/NavigationHubControl.cs

DevExpress sources: C:\Program Files\DevExpress 26.2\Components\Sources (26.2.3).

# The design

- Both apps stay on FrameworkSettingsCompatibilityMode.Latest and take the new 26.2 icons (the owner's choice).
- Blazor cards draw icons with `XafImage`. WinForms cards draw `WinImageLoader.Instance.GetIcon(name, LookAndFeel).SvgImage`
  with the skin's palette, cached per image name; the cache is emptied when the look and feel changes.
- `HubButtonData.ImageUrl` and its data-URI code are gone, since nothing uses them.
- CSS variables follow the names in the 26.2.3 Fluent theme, with Bootstrap fallbacks for the classic themes.
- WinForms card colours also look up the names the WXI skin uses. Before, WXI always got the fallback colours, which
  made the hub light on a dark WXI palette.

Already checked by running it: both solutions build; Blazor in Fluent light, Fluent dark, Blazing Berry and Blazing Dark;
WinForms in WXI light, WXI switched to the Darkness palette at runtime, and Office 2019 Black.

# Earlier rounds

round-1-plan-out.md and round-1-plan-decisions.md in this folder.

# Accepted, do not report

- The out-of-repo project reference to XafRoleChooser (card BUILD-001).
- No runtime admin UI for the hub (card NAV-001).
- Missing decimal precision on the demo entities.
- The hub's native scroll bar stays light on dark WinForms skins (it did before this change).

# Scope

Correctness of this change: wrong behaviour at runtime, exceptions, resource leaks, package versions that do not fit
together, documentation that states something false. Not wanted: style, naming, praise, features deferred to later
cards. An empty findings list is the right answer when the change is sound; do not pad.

# Questions

1. For each finding of earlier rounds: FIXED / NOT FIXED / OBSOLETE, with evidence (file:line or the test that proves
   it). Is that test real and does it exercise that path?
2. `GetButtonImage` runs inside painting and no longer catches exceptions. Which image name or skin state makes
   `GetIcon`, `GetSvgPalette` or `Render` throw, or return something that breaks the drawing code after it?
3. Is the cached image ever used after `ClearImageCache` disposed it, and does `LookAndFeel.StyleChanged` fire for a
   palette change as well as a skin change?
4. Does `XafImage` with an unknown, empty or custom embedded image name behave no worse than the old `img` tag?
5. Does anything in either repo, documentation included, still use or describe what was removed?
6. Every ASSUMPTION the design depends on: name the test that proves it, or say none exists.

# Finding format

Severity BLOCKING (a leak, data loss, more open than the spec, injection, or a wrong claim the design rests on),
SHOULD-FIX or ACCEPTED-RISK; the file and line; the concrete input that goes wrong; a fix; VERIFIED or ASSUMPTION.
Write findings as soon as you have them; be economical with tool calls.

The last line exactly: `BLOCKING: n, SHOULD-FIX: n, ACCEPTED-RISK: n`
