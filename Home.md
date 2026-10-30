# LUMAMATTERS

LUMAMATTERS is a desk planner for projection mapping. Load a 3D model of the venue, place projectors from a maker database, and see where the light lands, how bright it is, where images overlap and how big the pixels are. It is a Windows desktop program that runs offline on your own PC. No accounts, no cloud, no telemetry. Your projects are plain files in a folder you choose.

This manual describes version 1.1.0, a free beta. See [What's new](Whats-New) for the changes since 1.0.0.

> **Planning aid.** LUMAMATTERS is a planning aid. Its numbers (lux, pixel size, throw distance, overlap) come from maker data and simplified models and can be wrong. No guarantee of correct data is given. Check critical values against the maker's spec sheets and on site.

![LUMAMATTERS main window](images/home-main-window.png)

## Who it is for

Projection-mapping, LED and AV people who plan shows at the desk: pick projectors and lenses, find positions, check brightness and blends, hand a report to a client or crew.

## What it is

- A Windows desktop app (installer or portable exe). No browser, no server, no network needed once installed.
- A planner for 1 to 8 projectors at full speed, up to 16 with a slow-performance warning.
- A 3D view of your venue model (from Blender or any tool that exports glTF / GLB, FBX or OBJ), up to about 500,000 triangles.
- Throw, lens shift, lux, overlap and pixel-density views based on Panasonic and Epson spec data.
- Variations (versions of the projector rig in one venue) with a side-by-side Compare.
- A report editor that prints to PDF.

## What it is not

- Not a media server. No video goes to projectors; no live output.
- Not an on-site calibration or warping tool.
- Not a light-physics renderer: no surface reflectance, no contrast or black level. See [Physics model and limits](Physics-Model).
- Not an LED planner yet.

## Pages

**Getting started**
- [What's new](Whats-New)
- [Install](Install)
- [First start and workspace](First-Start-and-Workspace)
- [Projects and snapshots](Projects-and-Snapshots)
- [Working on several machines](Several-Machines)

**Interface**
- [Interface tour](Interface-Tour)
- [Menus](Menus)
- [Outliner](Outliner)
- [Properties](Properties)
- [Summary and History](Summary-and-History)
- [3D view](3D-View)
- [View modes](View-Modes)
- [Keyboard shortcuts](Keyboard-Shortcuts)

**Workflow**
- [Blender export and import](Blender-Export-and-Import)
- [Placing projectors](Placing-Projectors)
- [Analysis: lux, overlap, pixels](Analysis)
- [Variations and Compare](Setups-and-Compare)
- [Measure tools](Measure-Tools)
- [Textures](Textures)
- [People](People)
- [Report and PDF](Report-and-PDF)
- [Share a view-only scene](Share-a-view-only-scene)
- [Test patterns](Test-Patterns)

**Reference**
- [Projector database](Projector-Database)
- [Physics model and limits](Physics-Model)
- [Project files](Project-Files)
- [FAQ and troubleshooting](FAQ)
- [Glossary](Glossary)

New here? Start with [Install](Install), then run **Help > Tutorial** in the app.

Something wrong or missing? Choose **Help > Send feedback…** in the app. It builds a short report you can read, copy or open in your mail program. See [Menus](Menus#send-feedback).

See also: [Install](Install), [Interface Tour](Interface-Tour), [FAQ](FAQ), [Glossary](Glossary)

---

© 2026 LumaLux. Free to use during the beta; see [Install](Install#licence) for the licence summary.

Panasonic, Epson and other product names are trademarks of their owners, used only to identify compatible products. LUMAMATTERS is not affiliated with or endorsed by them. Projector data comes from public spec sheets and may contain errors.

[Download](https://github.com/LMXtinker/LUMAMATTERS-releases/releases) (coming soon: the first beta build is not published yet) · [Impressum](https://lmxtinker.github.io/LUMAMATTERS-manual/impressum.html) · [Privacy](https://lmxtinker.github.io/LUMAMATTERS-manual/privacy.html)

