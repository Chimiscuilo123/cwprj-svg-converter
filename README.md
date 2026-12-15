<p align="center">
  <img src="assets/banner.png" alt="CWPRJ ⇄ SVG — Cut File Converter" width="100%">
</p>

# CWPRJ ⇄ SVG — Cut File Converter

A focused Windows desktop utility for moving vector cut-file projects between **Brother CanvasWorkspace `.cwprj`** and **layered `.svg`** files. It has a technical, low-glare interface, automatic format detection, and a fully local conversion pipeline.

**[Download v1.0.0 for Windows 10 / 11 (64-bit)](https://github.com/Chimiscuilo123/cwprj-svg-converter/releases/latest)**

> This repository distributes the compiled application and its documentation. The application source code is not published here.

## Highlights

- **Automatic direction detection.** Add or drag in `.cwprj` and `.svg` files; the app identifies the input format and selects the matching conversion path. There are no mode tabs to manage.
- **Three interface languages.** Switch live between **English, Español, and Português** from the language menu in the header. Files, previews, and current work are kept when the language changes.
- **CWPRJ → SVG without losing the layer structure.** Produces a faithful main SVG, a print-ready outline version, per-cut SVGs, plotter-oriented outlines, a documentary copy with hidden guides disabled, and PNG previews.
- **SVG → editable CWPRJ projects.** Packages vector paths, shapes, groups, layers, colors, transforms, and a real design thumbnail into a project you can open in Brother CanvasWorkspace.
- **Automatic divider lines.** Detects the visible artwork groups and the whitespace between them, previews orange divider guides, and exports a separate vector SVG containing the lines. This is optional and does not alter the other outputs.
- **Hidden-guide controls.** Preview hidden guides in orange or inspect artwork as strengthened cut outlines without changing the exported vectors.
- **Local processing.** No accounts, telemetry, or uploads. Files stay on the computer.
- **Ranch-Geek.** The footer button opens the author's Facebook, PayPal, and Telegram pages in the default browser.

![English interface — CWPRJ to layered SVG](assets/screenshots/cwprj-to-svg.png)

## Download and run

1. Open the **[latest release](https://github.com/Chimiscuilo123/cwprj-svg-converter/releases/latest)**.
2. Download **`CWPRJ_a_SVG.exe`**.
3. Place the executable in a local folder and run it. Python, an installer, administrator rights, and an internet connection are not required.

The executable is **not code-signed**, so Windows SmartScreen may show a warning the first time. Select **More info → Run anyway** only if you downloaded the file from this official repository.

The release includes `SHA256SUMS.txt`. For v1.0.0 the executable SHA-256 is:

```text
9c31c8922cd56cc08eec1211c3f9f72df9c1fae09e6a56813b22ffd4c22e0f0f
```

Windows 10 or Windows 11, 64-bit, is required.

## Quick start

1. **Add files.** Click the drop area, drag files onto the launcher/executable, or use **Folder…** to scan a folder for `.cwprj` and `.svg` files.
2. **Check the detected direction.** The header shows either *CWPRJ detected → will convert to layered SVG* or *SVG detected → will convert to an editable CWPRJ project*.
3. **Choose options** in the left panel. All output variants are enabled by default for CWPRJ input.
4. **Choose the output folder.** The default is a folder in Documents; existing results are never overwritten. A numeric suffix is added when needed.
5. **Convert.** Progress, the final status, and the output location appear in the footer.
6. **Inspect the results.** Use **Open output** to open the destination folder.

### CWPRJ → SVG

| Option | Result |
| --- | --- |
| Main SVG with fills | Faithful SVG with original groups/layers, fills, strokes, and rotations |
| Main SVG with outlines only | Same geometry without fills, with black 0.35 mm outlines for cutting workflows |
| One SVG per cut for pen plotters | Separate outline SVG for each top-level cut group |
| One SVG per cut with fills | Separate filled SVG for each top-level cut group |
| Copy with hidden guides turned off | Documentary copy that keeps hidden guides as `display="none"` |
| PNG previews | Faithful preview and outline preview |
| Create automatic divider lines | Extra line-only SVG and PNG preview that separate visible artwork groups |

Preview-only controls:

- **Show hidden guides in preview** — draws original hidden guides as orange dashes.
- **View as cut outlines** — thickens displayed outlines for inspection; exported files are unchanged.
- **Create automatic divider lines** — also annotates the live preview in orange.

The automatic divider list is saved as **`<name>_lineas_division.svg`** with 0.35 mm black strokes. With the supplied demo project, the routine detects six artwork groups and creates a separate cell around each one.

### SVG → CWPRJ

1. Add one or more `.svg` files.
2. Keep **Editable CWPRJ project** selected.
3. Optionally keep **Include real design thumbnail** selected to create a preview image with a locally installed Chrome or Edge.
4. Convert and open the resulting `.cwprj` in Brother CanvasWorkspace.

SVG support is intended for vector artwork: paths and Bézier curves, basic shapes, groups and layers, solid fills and strokes, transforms, and thumbnails. Convert live text to outlines first. Raster images, external fonts, gradients, patterns, filters, and masks are not supported as editable CWPRJ objects.

![English interface — SVG to editable CWPRJ](assets/screenshots/svg-to-cwprj.png)

## Languages

Use the **Language / Idioma** menu at the top right. Every visible label, option, dialog, and progress state is localized in the same running window.

| Language | Interface name | Footer button |
| --- | --- | --- |
| English | `Language: English` | Convert automatically |
| Español | `Idioma: Español` | Convertir automáticamente |
| Português (Brasil) | `Idioma: Português` | Converter automaticamente |

The selected language also applies to temporary status messages such as preview preparation and conversion completion. File contents and conversion logic are identical in every language.

Portuguese interface preview:

![Portuguese interface — CWPRJ to SVG](assets/screenshots/portuguese-interface.png)

## Demo artwork

The screenshots use an original geometric test design made specifically for this repository. No customer artwork is included.

- [Demo SVG](examples/ranch-geek-demo.svg) — six original colored vector marks.
- [Demo CWPRJ](examples/ranch-geek-demo.cwprj) — generated from that SVG with this application; open it in the app to explore CWPRJ → SVG and the automatic divider preview.

These files are small, non-production examples for trying the interface and preview features.

## Compatibility and verification

The v1.0.0 executable was exercised on Windows 11 with:

- a `.cwprj` project from Brother CanvasWorkspace, producing all variants including the automatic divider SVG and PNG previews;
- a 76-piece vector SVG, producing a `.cwprj` that opened in Brother CanvasWorkspace;
- Spanish, English, and Portuguese interface switching in the same running window;
- independent checks of the translated default, progress, preview, and completion states;
- the Ranch-Geek button, verified to submit the three configured URLs to the default browser.

The demo project in this repository was generated with the released executable and reopened in both conversion directions during testing.

This software is an independent utility and is not affiliated with or endorsed by Brother. CanvasWorkspace is a trademark of its respective owner. No physical cutting machine was used for the v1.0.0 checks; review scale and previews with scrap material before production work.

## Privacy

- Conversion, decryption/encryption, geometry processing, and output generation run locally.
- The app does not send files, analytics, or telemetry anywhere.
- Chrome or Edge is used **locally in headless mode** when available to render SVG previews and the optional thumbnail.
- The Ranch-Geek button is the only feature that intentionally opens external websites, and only when you click it.

## License and credits

Application, documentation, demo artwork, and Ranch-Geek branding: **© 2026 Ranch-Geek. All rights reserved.**

The executable bundles third-party runtime components under their respective licenses. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

