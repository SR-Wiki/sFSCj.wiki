# Getting started — Fiji/ImageJ

This guide describes the **sFSCJ** GUI plugin for Fiji/ImageJ.

## Choose the build for your platform

The README lists prebuilt plugin JARs and separate native-dependency archives. **Do not mix** ND4J, JavaCPP and OpenBLAS native JARs across operating systems or architectures.

| Platform | Plugin JAR | Native dependencies |
| --- | --- | --- |
| Windows x86_64 | [JAR](https://github.com/SR-Wiki/sFSCj/raw/refs/heads/main/target/fiji-windows-x86_64/plugins/sFSCJ_-0.1.11.jar) | [ZIP](https://github.com/SR-Wiki/sFSCj/raw/refs/heads/main/target/fiji-windows-x86_64/jars.zip) |
| Linux x86_64 | [JAR](https://github.com/SR-Wiki/sFSCj/raw/refs/heads/main/target/fiji-linux-x86_64/plugins/sFSCJ_-0.1.11.jar) | [ZIP](https://github.com/SR-Wiki/sFSCj/raw/refs/heads/main/target/fiji-linux-x86_64/jars.zip) |
| macOS Apple Silicon | [JAR](https://github.com/SR-Wiki/sFSCj/raw/refs/heads/main/target/fiji-macosx-arm64/plugins/sFSCJ_-0.1.11.jar) | [ZIP](https://github.com/SR-Wiki/sFSCj/raw/refs/heads/main/target/fiji-macosx-arm64/jars.zip) |

The project documents Java 8+ for its Windows/Linux stack and Java 11+ for its ARM64 macOS stack. The listed Windows test platform is Windows 10, ImageJ 1.54p and Java 21.0.7.

### Install

1. Close Fiji. A **separate Fiji installation** is recommended when checking for native-JAR conflicts.
2. Remove any older `srFRCJ_-0.1.11.jar` from `Fiji.app/plugins/`, then copy the renamed `sFSCJ_-0.1.11.jar` plugin JAR into `Fiji.app/plugins/`. Do not install both versions together.
3. Back up any conflicting `javacpp-*`, `nd4j-*` or `openblas-*` JARs from `Fiji.app/jars/` before replacing them.
4. Unpack the matching native archive and copy its `jars/` contents to `Fiji.app/jars/`.
5. Restart Fiji and open the sFSCJ menu.

### Alternative: build from Maven source

```bash
# Windows
mvn -f pom-windows.xml clean package
# Linux
mvn -f pom-linux.xml clean package
# macOS Apple Silicon
mvn -f pom-macos.xml clean package
```

Building from Maven is an **alternative** to downloading prebuilt JARs, not an additional mandatory installation step.

## Where the commands appear

Open an image or volume in Fiji, then use:

- **Plugins → sFSCJ → sFRC**
- **Plugins → sFSCJ → sFSC**
- **Plugins → sFSCJ → srFRC - resolution mapping**

These menu labels come from the plugin's `plugins.config` entry.

## Pixel Size and Image Properties

The plugin may populate its Pixel Size fields from **Image → Properties**. The dialog fields remain editable, and **the values confirmed or entered in the dialog take precedence** over Image Properties. All Fiji plugin pixel/voxel spacing inputs are in **nm**; check XY versus Z separately for volumes.

## Demo datasets

Download and extract the [example data](https://github.com/SR-Wiki/sFSCj/releases/download/v1.0/example_data.zip). For screenshots and the existing step-by-step plugin guide, see [Plugin features and usage](https://github.com/SR-Wiki/sFSCj/blob/main/docs/pluginFeatures.md).

---

[Wiki home](https://github.com/SR-Wiki/sFSCj/wiki/Home) · [Repository](https://github.com/SR-Wiki/sFSCj)
