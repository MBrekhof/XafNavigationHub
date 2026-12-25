REVIEW ONLY. Do not change files, do not run state-changing git, do not start processes or builds. Never open
appsettings.Development.json or appsettings.Local.json. Web search is not needed.

# What is reviewed

A plan (nothing is built yet) to upgrade C:\Projects\XafNavigationHub (branch rolechooser) from DevExpress 26.1.6 to
26.2.3. It is a DevExpress XAF demo app, .NET 10, EF Core, with a Blazor Server and a WinForms frontend. It
project-references the sibling library C:\Projects\XafRoleChooser\src\RoleChooser, which has to move with it.

Both working trees hold an uncommitted, complete 26.1.4 -> 26.1.6 package bump. Read the working tree, not HEAD.

Key files:
- XafNavigationHub/XafNavigationHub.Module/Controllers/NavigationHubController.cs
- XafNavigationHub/XafNavigationHub.Blazor.Server/Editors/NavigationHubComponent.razor, Controllers/HubTabController.cs,
  Startup.cs, Program.cs, BlazorApplication.cs, Pages/_Host.cshtml
- XafNavigationHub/XafNavigationHub.Win/Editors/NavigationHubControl.cs, Editors/NavigationHubWinController.cs,
  Controllers/HubTabWinController.cs, Program.cs, Startup.cs, WinApplication.cs, WinModule.cs
- XafNavigationHub/XafNavigationHub.Module/Model.DesignedDiffs.xafml and the Model.xafml of each frontend
- all *.csproj files
- C:\Projects\XafRoleChooser\src\RoleChooser (all of it)

DevExpress sources: C:\Program Files\DevExpress 26.2\Components\Sources (26.2.3) and
C:\Program Files\DevExpress 26.1\Components\Sources (26.1). Compare the two where behaviour matters.

# The plan

1. XafRoleChooser first: DevExpress.* 26.1.6 -> 26.2.3, EF Core 10.0.11 -> 10.0.16, in the library and its demo app.
2. Hub: DevExpress.* 26.1.6 -> 26.2.3; Microsoft.EntityFrameworkCore.* 10.0.11 -> 10.0.16; Microsoft.CodeAnalysis.*
   5.0.0 -> 5.6.0; Microsoft.Data.SqlClient 6.1.6 -> 6.1.8; Microsoft.Extensions.Configuration(.Json) 10.0.11 -> 10.0.16.
   These are the minimums 26.2.3 and the EF Core SQL Server provider ask for. Five other repos made the same move.
3. Stay on .NET 10 and EF Core 10. No move to .NET 11, EF Core 11 or the new Blazor Web App template.
4. Smoke test both frontends: Admin and HrManager log in, role chooser, hub cards with icons, pin/unpin, re-filtering
   after a role choice, light and dark theme.

Known suspicion: 26.2 changes the default icon source (DevExpress Icon Library), and WinForms apps use SVG by default
unless ImageLoader.UseLegacyIconMapping is true or the compatibility mode is v26_1 or lower. Both Program.cs files set
FrameworkSettingsCompatibilityMode.Latest.

# Accepted, do not report

- The out-of-repo project reference to XafRoleChooser (card BUILD-001).
- No runtime admin UI for the hub (card NAV-001).
- Missing decimal precision on the demo entities.

# Scope

What in this upgrade breaks at compile time, breaks at runtime, or silently changes behaviour in these two repos.
Not wanted: style, naming, praise, general upgrade advice, features. An empty findings list is the right answer when
the plan is sound; do not pad.

# Questions

1. (No earlier rounds.) Which API used in either repo is removed, renamed, obsolete or has a changed signature in 26.2.3?
2. Icons: for every ImageName in Model.DesignedDiffs.xafml, does ImageLoader.GetLargeImageInfo / GetImageInfo still
   resolve it in 26.2.3 on Blazor and on WinForms under CompatibilityMode.Latest, and do ResolveImageUrl
   (NavigationHubController) and GetButtonImage (NavigationHubControl) still handle what comes back (ImageBytes,
   IsSvgImage, ImageUrl, IsUrlEmpty)?
3. Which FrameworkSettingsCompatibilityMode.Latest defaults changed between 26.1 and 26.2, and which touch these apps?
4. RoleChooser: does the reflection in RoleChooserWindowController (GridView, OptionsSelection, MultiSelectMode) and the
   role filtering still work on 26.2.3, including the 26.2 changes in EF Core Security?
5. Do HubTabController (Blazor), HubTabWinController and the navigation re-execute path still work with the 26.2
   tabbed MDI and navigation code?
6. Login: does a user stored with an older password hash still log in on both frontends, and do existing auth cookies
   survive?
7. Is anything missing from the package list in the plan (conflicts, NU1605 downgrades)?
8. Every ASSUMPTION the plan depends on: name the check that proves it, or say none exists.

# Finding format

- severity: BLOCKING (data loss, a leak, does not build or start, or a wrong claim the plan rests on), SHOULD-FIX or
  ACCEPTED-RISK
- file and line
- the concrete input or step that goes wrong
- a fix
- VERIFIED (say which source you read) or ASSUMPTION

Write findings as soon as you have them; be economical with tool calls. Answer the numbered questions briefly after the
findings.

The last line is exactly: BLOCKING: n, SHOULD-FIX: n, ACCEPTED-RISK: n
