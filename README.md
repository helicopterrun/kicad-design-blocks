# kicad-design-blocks

Shared, reusable KiCad 10 design blocks: tested subcircuits you drop into a schematic
instead of drawing them again.

| What | Contents |
|---|---|
| `lvds-driver-v1.kicad_blocks/` | Design-block library from the LVDS Driver V1 board: TPS61165 backlight boost, AP63203 12 V → 3.3 V buck, TPS65150 panel bias, STM32F072 USB-to-I2C touch bridge |
| `Regulators/TPS54308/` | A TPS54308 buck regulator as a stand-alone KiCad project |
| `buck_5v_tps54308.kicad_sch`, `ldo_3v3_ams1117.kicad_sch` | Single-sheet regulator blocks (5 V buck, 3.3 V LDO) |
| `jlcpcb_basic_approved.csv` | JLCPCB "Basic" parts list in the `approved_parts.csv` format (generated; don't hand-edit) |

## Use it in KiCad (one-time setup)

1. Get the repo. The Windows bootstrap in `kicad-bench/windows-onboarding` clones it to
   `%USERPROFILE%\kicad-stack\kicad-design-blocks` for you. Otherwise:
   `git clone https://github.com/helicopterrun/kicad-design-blocks.git`
2. In KiCad's main window: **Preferences ▸ Manage Design Block Libraries**.
3. On the **Global Libraries** tab, click the folder icon (*Add existing library*) and pick
   `lvds-driver-v1.kicad_blocks`.
4. Click **OK**.

To use a block: in the Schematic Editor, **Place ▸ Design Block** (or the design-block
panel on the right), pick a block, and click to drop it.

The single `.kicad_sch` files aren't a block library. Open them with **File ▸ Open** to
look, or copy what you need. You can also add one as a hierarchical sheet with
**Place ▸ Hierarchical Sheet** and point it at the file.

## Known gaps

- **Some symbol libraries aren't in this repo.** The blocks reference the
  `0_Project_Defaults`, `0_External` and `0_Texas_Instruments` libraries; only
  `0_Passives` is shipped. The symbols are embedded in each schematic, so the blocks
  place and work fine. But **Tools ▸ Update Symbols from Library** and library checks
  will warn that those libraries are missing. That's expected; ignore it.
- `Regulators/TPS54308/README.md` is a leftover project template.
