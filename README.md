# Crow's NES Custom Character Tool

A browser-based editor for replacing character graphics in NES ROMs.

## Use
1. Open the published GitHub Pages site (after enabling Pages / the deployment workflow).
2. Choose an iNES 1.0 or NES 2.0 `.nes` ROM with CHR-ROM.
3. Select a graphics tile, edit its 8×8 pixels, then export the modified ROM.
4. Test the exported ROM in an NES emulator.

## Current scope
- Edits 2bpp NES CHR-ROM tiles only.
- Does not change gameplay, abilities, levels, or code.
- Does not automatically locate Mario's animation tiles.
- Supports NES 2.0 PRG/CHR size fields (including exponent-multiplier sizes), trainers, and mapper number display.
- CHR-RAM-only ROMs are not supported yet; unusual mapper-specific layouts may need special handling.
- ROM processing happens locally in the browser; the ROM is not uploaded.

Keep a backup of your original ROM. Only use ROM files you are legally permitted to modify.
