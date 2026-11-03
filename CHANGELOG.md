# Changelog

## 1.1.0

### Changed

- color-ui now depends on `canopy/color` (`1.1.0 <= v < 2.0.0`) and no longer
  carries its own copy of the color math or color parsing. In `ColorUi.Internal.Channel`:
  - `Color` is now `type alias Color = Color.Rgba` (same record shape:
    `red`, `green`, `blue`, `alpha`, all 0.0–1.0).
  - `rgbToHsl`, `hslToRgb`, `colorToHex`, `hexToColor` and `colorToCssRgba`
    are thin wrappers over `Color.toHsla`, `Color.fromHsla`, `Color.toHex`,
    `Color.fromHex` and `Color.toCssString`. Hue stays in degrees (0–360) in
    color-ui and is converted to/from canopy/color's 0.0–1.0 turns at the
    boundary.
  - The private helpers `computeHsl`, `hueToRgb`, `parseHex*`,
    `expandNibble`, `hexCharAt`, `hexByteAt`, `charToHex`, `byteToHex` and
    `hexDigit` are removed (they were never exposed).

- `ColorUi.ColorField` parses input with canopy/color's
  `Color.Names.fromCssString` (CSS Color 4), falling back to `Color.fromHex`
  for hex typed without `#`. Its private `parseRgbString`, `parseHslString`
  and `orElse` are removed. As a result the field now accepts, in every
  `ColorFormat`:
  - `rgba()` and `hsla()`, alpha (`rgb(0 255 0 / 50%)`), percentages
    (`rgb(0%, 100%, 0%)`), the modern space syntax, hue angles
    (`hsl(0.5turn 100% 50%)`), non-integer components
  - named colors (`lime`, `RebeccaPurple`) and `transparent`
  - `rgb()` / `hsl()` input while the format is `Hex` (previously only hex was
    accepted in `Hex` mode)

  The format now only selects how an accepted color is displayed.

### Fixed

- `ColorField` (and so `ColorPicker`'s field) lost a translucent color's
  alpha: the displayed text was always `#rrggbb` / `rgb()` / `hsl()`, and a
  Blur re-parses the displayed text, so focusing the field and tabbing away
  emitted `ColorChanged` with alpha 1 and reset the picker's alpha slider.
  Translucent colors are now displayed as `#rrggbbaa`, `rgba(r, g, b, a)` or
  `hsla(h, s%, l%, a)` (alpha rounded to three decimals); opaque colors keep
  the short forms.
- README: the Quick Start used APIs that do not exist (`ColorPicker.init`
  with no arguments returning a `Cmd`, a three-tuple `update`,
  `Color.fromHsl`, a `view` taking `{ color, label }`). It now matches the
  real API and is compiled and run by `tests/Test/Readme.can`.
- README: every component section now lists the real signatures and types:
  `init` takes a record, `update` takes `Config` and returns
  `( State, Maybe OutMsg )`, `view` takes `Config` and `ViewConfig msg`;
  `ColorPicker.Config` is `{ id, showAlpha, showField }`; `ColorSwatch` is
  stateless; `ColorField.OutMsg` is `InputInvalid` (not `InvalidInput`);
  the `simple` functions take positional arguments plus `State` and the
  `simple*` builders (the previously documented `SimpleAttribute`
  constructors and port-backed internal state did not exist).

### Behaviour notes

- `ColorField` input that is out of range is clamped as CSS does instead of
  rejected: `rgb(0, 300, 0)` is accepted as `rgb(0, 255, 0)`. Malformed input
  (`rgb(0, 255)`, mixed separators, `hsl(120, 100, 50)` without `%` in the
  legacy syntax) is still rejected with `InputInvalid`.
- Out-of-range channel values passed to the conversion functions are now
  clamped to 0.0–1.0 (canopy/color's constructors clamp). Previously, for
  example, `colorToCssRgba { red = 1.5, ... }` produced `rgb(383,...)`; it now
  produces `rgb(255,...)`. In-range values produce identical output.
- The CSS output format is unchanged: `rgb(R,G,B)` when opaque,
  `rgba(R,G,B,A)` otherwise.
- Saturation is computed with canopy/color's formula, which is bounded by
  1.0 without an explicit clamp; no test expectation changed.

### Migration

No source changes are needed. Code that built `Channel.Color` records keeps
working; it can now also pass those records straight to
`Color.fromRgba` / receive them from `Color.toRgba`.

## 1.0.0

- Initial release.
