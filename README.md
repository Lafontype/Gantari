# Gantari

**Gantari** is a modern sans-serif typeface with a geometric touch, designed by Anugrah Pasau from Lafontype. Rather than being strictly geometric, its proportions are optically balanced so every character feels harmonious—equally effective for bold display headlines and comfortable to read at small body sizes.

Available as a Variable Font alongside 18 static styles (Thin through Black, in Upright and optically corrected Italic), Gantari v2.000 includes 451 glyphs with extended Latin language support and OpenType typographic features including ligatures, fractions, superscripts, subscripts, and localized forms.


![Lafontype - Gantari 1](documentation/Lafontype%20-%20Gantari%201.png)


## What's New in v2.000
- **Expanded Character Set:** Increased from 373 to **451 glyphs** (Lafontype Latin 451), adding extended Latin letters, currency/technical symbols, ligatures (`ff`, `ffi`, `ffl`, `fj`), and full small-figure sets.
- **New OpenType Features:** Added `numr`, `dnom`, `subs`, and `sinf` (alongside existing `aalt`, `case`, `ccmp`, `frac`, `liga`, `locl`, `ordn`, `sups`, `kern`, and `mark`).
- **Hinting, Tables & Webfonts:** Added CFF autohinting for static OTFs, `STAT` tables on all static binaries, `MVAR` tables on variable fonts, and variable WOFF2 webfonts.
- **Bug Fixes & QA:** Fixed Upright vs. Italic advance width mismatches on 7 glyphs, cleaned up redundant/control glyphs, updated vendor ID (`LAFT`) and metrics, and passed FontBakery (`check-universal`) with 0 fails/errors.

See [CHANGELOG.md](CHANGELOG.md) for full release notes.

## Quality Assurance
All variable and static binaries are validated with FontBakery (`check-universal`, 0 errors / 0 fails):
- [Variable TTF report](documentation/fontbakery/fontbakery_variable.md)
- [Static TTF report](documentation/fontbakery/fontbakery_ttf.md)
- [Static OTF report](documentation/fontbakery/fontbakery_otf.md)

## License
This Font Software is licensed under the SIL Open Font License, Version 1.1. See [OFL.txt](OFL.txt) for the full license text, or visit https://openfontlicense.org/.
