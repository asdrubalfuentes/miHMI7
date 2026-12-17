# Source logos

> 🇪🇸 Spanish original: [README.md](README.md)

Original vector files:

- `LOGO AYSAFI - Horizontal.svg` -> product brand (splash, centre)
- `Logo_minera.svg`              -> client company: Minera San Geronimo (splash, top)

## Regenerating the LVGL assets

Requires: `pip install pymupdf pillow`

```
python tools/img2lvgl.py "assets/logos/src/LOGO AYSAFI - Horizontal.svg" --name logo_aysafi  --max-w 250 --max-h 120 --bg 0xFFFFFF
python tools/img2lvgl.py "assets/logos/src/Logo_minera.svg"              --name logo_cliente --max-w 236 --max-h 44  --bg 0xFFFFFF
```

Generates `src/assets/logo_aysafi.{c,h}` and `src/assets/logo_cliente.{c,h}`
(TRUE_COLOR 16-bit format, composited on a white background = the splash background).
`src/ui/screen_splash.cpp` detects them with `__has_include`; if they do not exist,
it uses text placeholders and the project still builds.

Notes:
- `img2lvgl.py` rasterises the SVG with PyMuPDF and injects the `<style>` CSS into
  presentation attributes (MuPDF ignores the `.clsN{...}` classes).
- The splash has a WHITE background because both logos are designed for light backgrounds.
