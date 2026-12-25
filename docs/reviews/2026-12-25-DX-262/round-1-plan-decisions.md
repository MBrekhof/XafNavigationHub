# Round 1 (plan): decisions

- Reviewer: Gemini (agy), gemini-4-neon-xhigh, conversation 51cb914b-15d0-4dd1-a501-20e83f30cbee
- Wall time 11.3 minutes; model calls not reported by the tool (`num_turns` 1)
- Input 319,984 tokens (plus 4,683,377 cache reads), output 83,494; not priced by the tool
- Both working trees unchanged after the run

Counts: B/S/A = 2/1/1. No earlier rounds.

| Finding | Decision | Reasoning | Where |
|---|---|---|---|
| 1. WinForms hub icons vanish under Latest | TAKEN-DIFFERENTLY | Martin chose the new icons; the hub now draws through `WinImageLoader`. Confirmed in the 26.2.3 source, and found by Claude separately: `GetImageInfo` returns `new ImageInfo(name)` without bytes in Windows mode. | ImageLoader.cs, NavigationHubControl.cs |
| 2. Roslyn and SqlClient missing from the RoleChooser step | TAKEN | Confirmed: the RoleChooser demo Module pins CodeAnalysis 5.0.0 and SqlClient 6.1.6; the 26.2.3 and EF Core SqlServer 10.0.16 nuspecs ask for 5.6.0 and 6.1.8. | Plan step 1 |
| 3. Hub card CSS variables renamed in Fluent 26.2.3 | TAKEN | Confirmed by counting definitions in the 26.1.6 and 26.2.3 packages: three of the four names are gone, the new names exist. The fourth (`content-neutral-secondary-rest`) is not in 26.1.6 either. | NavigationHubComponent.razor:140-166 |
| 4. Blazor cards keep the old icons, sidebar gets the new ones | TAKEN | Martin chose the new icons; the cards now use `XafImage`. | NavigationHubComponent.razor |

Open point: Gemini says existing auth cookies survive. The BPGDemo upgrade commit (e3eb8ac) says older cookies are
refused there. Not settled; the worst case is signing in once more.
