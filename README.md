# autokey_stan

> 🌐 English | [繁體中文](README.zh-TW.md)

AutoKey (Linux X11) configuration snippets: text abbreviations and a few system-control scripts (display invert/off, screen brightness, hibernation, and X11 mouse-key toggles). This is a personal config export from around 2015, not a standalone application.

## Contents

| Path | Purpose |
| --- | --- |
| `abbr/` | AutoKey phrase/abbreviation expansions (including personal email shortcuts) |
| `script/display_invert.py` | invert display colours with `xcalib` |
| `script/display_off.py` | turn the display off via `xset dpms force off` |
| `script/hibernate.py` | hibernate via `sudo pm-hibernate` in a terminal |
| `script/screen_brightness1.py` | brightness menu; calls an external script under `~/Documents/bash/` |
| `script/screen_dark.py`, `screen_normal.py` | dark/normal screen presets using the same external script |
| `script/stan_clicks_on.py`, `stan_clicks_off.py` | use `xkbset` and `xmodmap` to turn keyboard keys into pointer buttons (or restore them) |
| `.*.json` | AutoKey metadata for each item |

## Usage

1. Install AutoKey on X11 (these snippets use X11 tools; Wayland is not supported as-is).
2. Copy the folders/files into your AutoKey configuration, or import the individual items.
3. Review each script before enabling it: several call `xcalib`, `xset`, `xkbset`, `xmodmap`, or `sudo pm-hibernate` and depend on the X11 session and installed packages.
4. `screen_brightness1.py` and the screen preset scripts expect a helper script at `~/Documents/bash/test`; create it or change the path.

The `abbr/` files contain personal abbreviations (including e-mail addresses). Replace them if you reuse this configuration.

## Tests / verification

No automated tests. Verify on an X11 session:

```bash
python3 -m py_compile script/*.py
```

Then manually trigger each AutoKey item in a safe session: check display colour changes, display power-off, brightness menu, screen presets, and that mouse-key toggles do not leave keys remapped (restore with the `_off` script). `xkbset` and `xmodmap` changes are session state — log out or re-run the off script if needed.

## License

GPL-3.0 — see `LICENSE`.
