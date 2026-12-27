# Cadence source guide

The [source archive](cadence-source.zip) preserves the relative paths and hidden library metadata of the original project. The 28 OpenAccess design files are byte-identical to their counterparts in the submitted project archive. Download the ZIP and [checksums](SHA256SUMS) into the same empty directory before extracting.

```sh
unzip cadence-source.zip
sha256sum -c SHA256SUMS
```

The checksum list covers both the ZIP and its 146 extracted files. Verify it before opening the design, since Virtuoso can update metadata.

## Inspect the design

1. Use a working copy on a case-sensitive filesystem. Preserve the hidden `.oalib` files.
2. Start from the extracted `cadence/` directory. The supplied `cds.lib` uses relative paths to the 11 project libraries. Add your site's standard library mappings for `analogLib`, `basic` and `gpdk180` and configure the local Spectre models. No device kit or model files are bundled.
3. In Library Manager, select library `TDC`, cell `TDC`, view `schematic`. The transient testbench is in the same library under `TDC_test`.
4. Resolve the missing counter symbol below before checking the hierarchy or generating a netlist. Verify pin names and connections against the original design. The archived screenshots provide visual references only.

## Contents

| Library | Cells | Available views |
|---|---|---|
| TDC | TDC, TDC_test | Schematic and symbol for TDC, schematic for the testbench |
| counter | counter | Schematic only |
| dff | dff, dlatch, test_dff | Schematics, plus dff and dlatch symbols |
| inv, inv_test | inv, inv_test | Inverter schematic and symbol, testbench schematic |
| Nand, nor | Nand, nor | Schematics and symbols |
| oscillator, new_oscillator | oscillator, new_oscillator | Both schematics and the new_oscillator symbol |
| thermal | thermal, thermal_test | Schematic and symbol for thermal, testbench schematic |
| encoder | encoder | Schematic and symbol |

## Dependencies and separate encoder cell

- **Counter symbol.** The top-level schematic references `counter.counter.symbol`. Only the counter schematic was supplied. Restore the original symbol or recreate it from the schematic and check its terminals against the parent instance.
- **8-to-3 encoder.** The separate `ENCODER_8X3/` folder contains schematic, symbol, layout and `av_extracted` views. Its original library context is incomplete. Keep it separate from the 16-to-5 encoder described in the report. It references the external `dhaval_dvd/or4` cell, which is absent. Restore the original library context and dependencies before opening this cell. The project mappings intentionally omit this standalone cell folder.
- **Extraction settings.** The Quantus command file inside `av_extracted` uses relative placeholders for the run directory and technology file. Set them to your local paths before use.

The archive excludes session locks, backup copies, command history and personal workspace settings. It contains no raw Spectre result database.
