# srFRC — spatially resolved resolution maps

Open a 2D image or time/frame stack and choose **Plugins → srFRC → srFRC - resolution mapping**.

## Main dialog

| Setting | Default/source | Meaning |
| --- | --- | --- |
| `Pixel Size` | Image properties or user input | Original XY spacing, **nm** |
| `If SingleFrame` | `true` | Complementary local pair from each image |
| `Threshold` | `3-sigma` | Alternative 1/7 hard threshold |
| `Block Size` | `64` | Rolling window width in pixels |
| `Skip` | `2` | Rolling step in pixels |
| `Stack Batch Processing` | `true` | All frames/pairs or currently displayed frame/pair |
| `Use Automatic Background` | `true` | Automatic Otsu background cutoff |
| `Monitor Changes` | `false` | Compare different background settings on current frame/pair; disables Batch |
| `Background Intensity` | `30` | Manual 0–255 background threshold |
| `Calculation Backend` | `ND4J` | Alternative `Legacy` implementation |

Optional background and batch controls are under **Advanced Settings**. Image → Properties may initialize the spacing field, but the **dialog value takes priority**.

## Stacks and displays

Batch ON processes N frames independently in single-frame mode or N−1 adjacent frame pairs in paired mode. Batch OFF uses the **currently active** Fiji frame/pair. Monitor mode also uses the active frame/pair only.

When Batch is ON and Monitor is OFF, the plugin is designed to show a **Float32 quantitative stack** and an **RGB preview stack with individual frame colorbars**. Different frames can have independent color scales; compare numeric values, not merely colours. Save the **Float32** map for analysis. The precise colour-limit policy may vary between plugin builds, so check the displayed colorbar endpoints in the version you run.

## Interpreting the map

- Output map values represent estimated local resolution in **nm**; smaller is finer.
- A map value of **0** denotes masked background or unavailable local resolution.
- Per-frame summary output includes **mean/min/max** resolution, rFRC value, and the **absolute background intensity threshold**.
- Numeric foreground statistics are computed on the analysis grid before display interpolation, so displayed map means need not exactly reproduce summary means.

There is no separate Plot toggle for the basic sFRC or srFRC GUI. See the [illustrated guide](https://github.com/SR-Wiki/srFRCj/blob/main/docs/pluginFeatures.md) for screenshots.

---

[Wiki home](https://github.com/SR-Wiki/srFRCj/wiki/Home) · [Repository](https://github.com/SR-Wiki/srFRCj)
