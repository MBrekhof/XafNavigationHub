# Session Handoff

## Current State

**Branch: `main`** (`rolechooser` was merged into it on 2026-12-25) - Phase 1 + RoleChooser integration, on **.NET 10 / DevExpress 26.2.3 / EF Core 10.0.16**
(DX-262, 2026-12-25). Both frontends build and were checked at runtime against the existing `XafNavigationHub` LocalDB.
The sibling repo `XafRoleChooser` is on the same versions (`31a1f1d`) and has to stay on the same XAF major/minor.

Open work lives on the ContextBoard (project 11); `TODO.md` / `docs/DONE.md` are board exports.

## Done this session (2026-12-25): DX-262, upgrade to 26.2.3

- Packages: `DevExpress.*` 26.2.3, `Microsoft.EntityFrameworkCore.*` and `Microsoft.Extensions.Configuration*` 10.0.16,
  `Microsoft.CodeAnalysis.*` 5.6.0, `Microsoft.Data.SqlClient` 6.1.8. The 26.1.6 step was never committed on its own.
- **Icons:** both frontends use the new Fluent icons. On WinForms that needs `WindowsFormsSettings.SetFluentIconStyle()` in
  `Program.cs` (the 26.2 default there is still Desktop Classic). In 26.2 `ImageLoader.GetImageInfo` returns no image bytes on WinForms, so
  the old code drew cards without icons. Blazor now uses `XafImage`, WinForms uses `WinImageLoader.Instance.GetIcon`.
  `HubButtonData.ImageUrl` is gone.
- **Blazor colours:** the Fluent CSS variables were renamed in 26.2 (`--dxds-color-bg`, `-border`, `-content`,
  `-content-subtle`). Classic themes don't define them and use the Bootstrap fallbacks.
- **WinForms colours:** WXI names its palette colours differently ("Background 0" for "Paint", and so on). The hub only
  knew the other names, so in WXI it always used fixed light colours, also on a dark palette. Fixed.
- Checked: Blazor with Playwright (role choice re-filters the hub, pin/unpin, card navigation, icons in Fluent light and
  dark, Blazing Berry, Blazing Dark). WinForms with screenshots (HrManager in WXI light, WXI switched to Darkness while
  running, Office 2019 Black; Admin through the role chooser). 0 exceptions in the log.
- Reviews: `docs/reviews/2026-12-25-DX-262/`.

## Next Steps

- **RC-007 / RC-001 checked by hand on 2026-12-25:** ticking HR and Sales in the WinForms chooser works. (Scripted mouse and
  keyboard input reaches the chooser but does not toggle its checkboxes.)
- **BUILD-001** - decouple RoleChooser (NuGet / submodule / vendor), so the Hub builds without the sibling checkout.
- **NAV-001** - Phase 2 runtime admin UI for hub config.
- **HUB-002** - the hub's scroll bar stays light on dark WinForms skins (cosmetic).

## Notes

- Blazor smoke recipe: from `XafNavigationHub/XafNavigationHub.Blazor.Server`, run
  `ASPNETCORE_ENVIRONMENT=Development ASPNETCORE_URLS=http://localhost:5000 bin/Debug/net10.0/XafNavigationHub.Blazor.Server.exe`;
  Admin / empty password; hub at `/NavigationHub_DashboardView`. WinForms exe:
  `XafNavigationHub/XafNavigationHub.Win/bin/Debug/net10.0-windows/XafNavigationHub.Win.exe`.
- XAF swallows some WinForms exceptions into the document text, so check WinForms with a screenshot, not only the log.
- To try a skin without touching the database: copy the Win output folder and add `Skin="..." Palette="..."` to
  `<Options>` in the copy's `Model.xafml`.
- Password hashing: both `PasswordCryptographer.UseSHA1_20K` and `UseSHA512_600K` are on in each `Program.cs`, so users
  from before 26.1 can still log in.
- EF Core warns at startup about decimal store types on the demo entities (`Employee.Salary`, `Product.Price`,
  `SalesOrder.TotalAmount`): old and cosmetic for a demo.
- WinForms user layout is persisted **in the DB** (`ModelDifferenceDbStore(..., "Win")` in `WinModule.cs`), not a file.
  If a layout with two "Main" tabs recurs, clear the `Win` row in `ModelDifferences` / `ModelDifferenceAspects` for
  that user.
- The solution references `..\..\..\XafRoleChooser`, so it only builds with that repo cloned next to this one (in the
  README; BUILD-001 removes the need).
