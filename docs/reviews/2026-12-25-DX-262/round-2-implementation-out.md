I read both diffs and traced the 26.2.3 sources. I built and ran nothing, and changed no files.

## Findings

### 1. SHOULD-FIX: the hub disposes images it does not own, so a second hub window can break the first
**Where:** `C:\Projects\XafNavigationHub\XafNavigationHub\XafNavigationHub.Win\Editors\NavigationHubControl.cs:267-268, 273-278, 478`, failing at line 211.

**Cause**
- `SvgImage.Render(size, palette)` returns the instance held in DevExpress's own render cache, not a private copy (`Win\DevExpress.Drawing\DevExpress.Drawing\Utils\Svg\SvgBitmap.cs`, `Render`).
- That cache belongs to the `SvgImage`. `WinImageLoader.Instance` is a singleton that caches the `IconRef` (`WinImageLoader.cs:186-208`), so every `NavigationHubControl` gets the same `Image` objects.
- The old code called `SvgImage.FromStream` per control, so its images were private. This is new with this change.

**Input that goes wrong**
1. Shift+click "Home" in the navigation. `GetPreferredNewWindowTargetByKeys` returns `Separate`, `IsNewWindowForced` is true, and a second hub opens (`ShowViewStrategies.cs:420-436, 469-470, 522-528`).
2. Close that second window. `Dispose` calls `ClearImageCache`, which disposes the shared images.
3. The first hub still holds them in `_imageCache`. Its next paint calls `g.DrawImage` on a disposed image, which throws `ArgumentException` in the Paint handler. Nothing catches it.

DevExpress's cache checks for disposed images before reuse. `_imageCache` does not.

`HubTabWinController` probably does not block step 2. It searches only `Explorers`, while a hub child form is registered under `Inspectors` (`ShowViewStrategies.cs:126-139`).

**Fix:** delete `_imageCache` and `ClearImageCache`, and call `Render` on each paint. `GetIcon`, `GetSvgPalette` and `Render` are already cached by DevExpress, and the render key includes the palette, so the `StyleChanged` handler only needs `Invalidate`. Passing `allowCache: False` is not enough, because `Render` looks in the cache before it checks that flag.

**Status:** VERIFIED in source for the shared ownership and the missing check. ASSUMPTION for the full click sequence, which I did not run.

### 2. SHOULD-FIX: HOW_TO_IMPLEMENT.md still describes the removed code and does not state the version it now needs
**Where:** `C:\Projects\XafNavigationHub\HOW_TO_IMPLEMENT.md:110` and `:3`.

**Input that goes wrong**
- Line 110 says the controller "Resolves icon images to URLs (base64 data URIs for SVG/PNG)". `ResolveImageUrl` and `HubButtonData.ImageUrl` are gone, so a reader following Step 4 looks for a property that does not exist.
- Line 3 only asks for "a working XAF app". The WinForms file it tells readers to copy now needs `WinImageLoader`. That source file exists in the installed 26.2 sources but not at the same path in 26.1. On 26.1 the copied control should not compile.

**Fix:** change line 110 to "Passes each button's `ImageName` to the UI, which draws the icon", and add "DevExpress 26.2 or later" to line 3.

**Status:** VERIFIED for line 110 and the missing file. ASSUMPTION for the 26.1 compile failure.

### 3. ACCEPTED-RISK: custom images look worse than before on both platforms
**Where:** `NavigationHubControl.cs:265`; `C:\Projects\XafNavigationHub\XafNavigationHub\XafNavigationHub.Blazor.Server\Editors\NavigationHubComponent.razor:64, 121`.

**Input that goes wrong:** a button whose `ImageName` is the app's own embedded image.
- **WinForms, PNG:** no icon. `AssemblyResourceImageSource.FindIcon` and `FileImageSource.FindIcon` only look for `.svg` (`ImageLoader.cs:599-620, 874-897`).
- **Blazor, coloured SVG or PNG:** a one-colour silhouette. `XafImage` draws non-library images as a CSS mask filled with `currentColor`. An opaque PNG becomes a solid square.

This is how 26.2 treats such images elsewhere in XAF, and all 10 images configured in this repo are DevExpress ones.

**Fix:** add to the `ImageName` row (line 269) that custom images must be SVG and appear in one colour on Blazor.

**Status:** VERIFIED in source.

## Answers

**1. Earlier findings**

| Round 1 finding | Status | Evidence |
|---|---|---|
| 1. WinForms icons vanish | FIXED | `NavigationHubControl.cs:265-267` uses `WinImageLoader`; finding 1 above is a side effect |
| 2. Roslyn and SqlClient versions | FIXED | Commit 31a1f1d, `XafRoleChooser.Module.csproj`: Roslyn 5.6.0, SqlClient 6.1.8 |
| 3. Renamed CSS variables | FIXED | `NavigationHubComponent.razor:138, 143, 161-164`; all four names are defined in the restored Fluent 26.2.3 package |
| 4. Blazor cards keep old icons | FIXED | `NavigationHubComponent.razor:64, 121` |

No automated test covers the hub icons or colours. The Hub repo has no test project, and the RoleChooser Playwright suite does not touch the hub. The evidence is the source plus your manual runs.

**2. What can throw or break in `GetButtonImage`**
- **Unknown or empty name:** safe. `GetIcon` returns null, null is cached and drawing is skipped.
- **Skin without SVG palettes:** safe. `GetSvgPalette` returns an empty palette.
- **Malformed custom SVG:** throws. `SvgLoader.ParseDocument` rethrows `XmlException`, which now escapes from Paint. The old code swallowed it. I did not file this because it needs a broken file shipped in the app.
- **Breaks the drawing after it:** only the disposed image in finding 1.

**3. Cache after disposal, and `StyleChanged`**
- Within one control, no: the dictionary is emptied in the same call that disposes. Across two controls, yes (finding 1).
- `StyleChanged` fires for both skin and palette changes. `SetSkinStyle` raises it after applying the palette, and it reaches the control through its parent look and feel. Your runtime switch to Darkness agrees with this.

**4. `XafImage` compared with the old `img`**
- **Empty name:** the same; the `@if` guard skips it.
- **Unknown name:** slightly worse. The old code drew nothing. Now a 32px element with `mask-image: url("")` is drawn. Whether it shows as a blank gap or a solid square depends on the browser (ASSUMPTION).
- **Custom image:** worse (finding 3).

**5. Leftovers**
- No code uses the removed members or the old CSS names. The one stale description is `HOW_TO_IMPLEMENT.md:110`.
- `C:\Projects\XafNavigationHub\SESSION_HANDOFF.md:5-6` still says 26.1.4 / EF Core 10.0.11. I assume it gets its normal end-of-session update.
- I found nothing stale in XafRoleChooser.

**6. Assumptions and what proves them**

| Assumption | Proof |
|---|---|
| Package versions fit together | Your builds; the Hub's restored assets show 26.2.3, EF Core 10.0.16, Roslyn 5.6.0 and SqlClient 6.1.8, with no NuGet warnings |
| WXI uses the second set of colour names | `wxi.skin.xml:449-459` for three of the four checked names plus your manual runs; no automated test |
| New CSS names exist in Fluent; classic themes use the fallbacks | Package contents and your manual runs; no automated test |
| The hub owns its rendered images | None, and it is false (finding 1) |
| Only one hub control is alive at a time | None; Shift+click contradicts it in source |
| `ImageName` is always a DevExpress image | None; true for this repo's model only |
| Existing auth cookies survive the upgrade | None; already recorded as open in round 1 |

BLOCKING: 0, SHOULD-FIX: 2, ACCEPTED-RISK: 1
