# CWPRJ ⇄ SVG — Cut File Converter v1.0.0

The first public release of the Ranch-Geek Windows desktop converter for Brother CanvasWorkspace `.cwprj` and layered `.svg` files.

## Highlights

- **Two verified conversion paths:** CWPRJ → SVG and SVG → CWPRJ, selected automatically from the input file extension.
- **CWPRJ → SVG variants:** faithful layered SVG, outline-only SVG, per-cut SVG sets for pen plotters, per-cut filled SVGs, documentary copy with hidden guides disabled, and PNG previews.
- **SVG → editable CWPRJ:** vector groups, layers, curves, colors, transforms, and a real thumbnail for CanvasWorkspace.
- **Automatic divider lines:** detects visible artwork groups, previews orange guides, and exports a separate line-only SVG plus PNG preview. Original artwork and other SVG variants are unchanged.
- **Hidden-guide previews:** reveal hidden guides in orange or strengthen outlines for inspection without altering exported files.
- **Trilingual interface:** live switching between English, Español, and Português. All labels, options, dialog messages, and progress states follow the selected language.
- **Softer technical interface:** carbon-gray flat surfaces, compact rectangular controls, small corner radii, Segoe UI, muted turquoise accent, and a flat custom icon.
- **Ranch-Geek footer button:** opens Facebook, PayPal, and Telegram automatically in the default browser.
- **Local by design:** no accounts, telemetry, or uploads.

## Screenshots

English interface — CWPRJ → layered SVG with automatic divider guides:

![English interface, CWPRJ to SVG](https://raw.githubusercontent.com/Chimiscuilo123/cwprj-svg-converter/main/assets/screenshots/cwprj-to-svg.png)

English interface — vector SVG → editable CWPRJ project:

![English interface, SVG to CWPRJ](https://raw.githubusercontent.com/Chimiscuilo123/cwprj-svg-converter/main/assets/screenshots/svg-to-cwprj.png)

Portuguese interface — the same project and features localized live:

![Portuguese interface, CWPRJ to SVG](https://raw.githubusercontent.com/Chimiscuilo123/cwprj-svg-converter/main/assets/screenshots/portuguese-interface.png)

## Download

Download **`CWPRJ_a_SVG.exe`** or the portable ZIP from the assets below.

- Platform: Windows 10 / 11, 64-bit
- Version: 1.0.0.0
- No installer, Python installation, or administrator rights required

The executable is not code-signed. Windows SmartScreen may ask for confirmation on first launch.

## Verification

The release executable was tested with a Creator-owned demo CWPRJ and demo SVG plus a larger private regression project. Those checks covered all CWPRJ → SVG output variants, SVG → CWPRJ generation, automatic divider lines, hidden-guide previews, the three interface languages, and the Ranch-Geek button URLs. No physical cutting machine was used for these checks.

The bundled demo files contain only the original geometric demonstration artwork included in this repository.

## SHA-256

See `SHA256SUMS.txt` in the release assets for the final checksums.

---

**Ranch-Geek** · [Facebook](https://www.facebook.com/diego.i.nuno/) · [PayPal](https://www.paypal.com/paypalme/DiegoisaacN) · [Telegram](https://t.me/DiklessNovatosG)
