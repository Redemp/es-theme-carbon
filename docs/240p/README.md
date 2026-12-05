# Carbon at 240p

Carbon now includes a compact layout for Batocera EmulationStation at **320×240**.

In **User Interface Settings → Theme Configuration → 240p**, choose:

- **Automatic** (default): use the compact layout at 320×240. Carbon's original layouts are preserved when 240p is inactive.
- **Enabled**: use the compact layout at the current resolution.

This theme option does not change the display's video mode. See [installation and layout details](../../readme-240p.txt).

## Examples

These are native EmulationStation captures at **320×240**, enlarged exactly **2× with nearest-neighbour scaling** to keep the pixels visible. They were rendered on a virtual display, rather than photographed from a television or handheld. The demonstration entries use artwork already included with Carbon; no game ROMs are included. Help prompts can differ with the frontend build, controller mapping and enabled features.

### System carousel

The original console artwork remains visible, with a fixed system heading, clock, Wi-Fi indicator and compact help row.

![Carbon system carousel at 320×240](system-view-240p-2x.png)

### System grid

![Carbon system grid at 320×240](system-grid-240p-2x.png)

### Detailed game list

![Carbon detailed game list at 320×240](detailed-view-240p-2x.png)

### Theme configuration

![Carbon theme configuration with the 240p option](theme-settings-240p-2x.png)

## Coverage and validation

The compact profile covers all ten stock System View choices, all ten game-list views, all twelve Background choices, all eight colour schemes and all seven Help Icons profiles. The clock and network indicator respect EmulationStation's visibility settings. Long names scroll, and missing artwork has a fallback.

Unselected game-list rows show Carbon's existing background. Removing the individual inactive row fills eliminates the dark seams between names while keeping the text size, row spacing, scrolling and selection highlight unchanged.

**Tested by Redemp on Batocera v44 and v45.**

Revision 8's row-background fix was checked in **18 configurations and 108 native captures** from a clean extraction of its complete ZIP. These checks covered Basic, Detailed and Video lists, all eight colour schemes, five row-count settings, selection movement and scrolling. The reproduced dark seam was absent after the fix. Text geometry and selection styling were also verified unchanged.

The previous Revision 7 baseline had **38 configurations and 226 captures**, covering every help profile, every game-list view, Wi-Fi and the menu background. Earlier layout reviews also exercised system-view transitions and the background choices. Automated rendering uses EmulationStation on Xvfb with llvmpipe and synthetic test data.

Static checks retained all 2,325 original files, preserved the original artwork bytes and verified the original XML semantics when 240p is inactive. The runtime patch modifies 13 existing XML files and adds 30 files. New help SVGs are under `art/buttons/`, Wi-Fi is under `art/icons/`, and menu artwork is under `art/`. EmulationStation source code and original system coverage are unchanged.

See the [validation summary](validation.json).
