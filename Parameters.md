# Parameters and defaults — Fiji/ImageJ

Inputs are controlled through **plugin dialogs**, not Python or MATLAB function arguments. All physical spacings are **nm**.

| Mode | Field | Default/source |
| --- | --- | --- |
| sFRC | `Pixel Size` | Image properties or user input |
| sFRC | `If SingleFrame` | `true` |
| sFRC | `Threshold` | `1/7 hard threshold` |
| sFRC | `Stack Batch Processing` | `true` |
| sFSC | `Pixel Size (XY)` / `Pixel Size (Z)` | Image properties or user input |
| sFSC | `If SingleFrame` | `true` |
| sFSC | `Threshold` | `1/7 hard threshold` |
| sFSC | `Z Sampling` | `false` |
| sFSC | `Low Angle`, `High Angle`, `Number of Cones` | `15`, `60`, `5` (degrees) |
| srFRC | `Pixel Size` | Image properties or user input |
| srFRC | `Block Size` / `Skip` | `64` / `2` |
| srFRC | `Threshold` | `3-sigma` |
| srFRC | `Stack Batch Processing` | `true` |
| srFRC | `Use Automatic Background` | `true` |
| srFRC | `Monitor Changes` | `false` |
| srFRC | `Background Intensity` | `30` (0–255) |
| srFRC | `Calculation Backend` | `ND4J` |

**`Image Properties` is the correct Fiji term.** Values entered/confirmed in the plugin dialog take precedence over the initial metadata-derived values. sFRC/srFRC Batch OFF uses the **currently active frame**, not necessarily the first. `Monitor Changes` forces Batch OFF for srFRC.

See [advancedParameters.md](https://github.com/SR-Wiki/srFRCj/blob/main/docs/advancedParameters.md) and the [illustrated plugin guide](https://github.com/SR-Wiki/srFRCj/blob/main/docs/pluginFeatures.md).

---

[Wiki home](https://github.com/SR-Wiki/srFRCj/wiki/Home) · [Repository](https://github.com/SR-Wiki/srFRCj)
