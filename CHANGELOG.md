# Changelog

All notable changes to the **Gantari** font family are documented in this file.

## [2.000] - 2026-11-29

### Added
- Expanded character set from **373 to 451 glyphs** (415 encoded + 36 unencoded, conforming to **Lafontype Latin 451**), adding 50 new Unicode code points:
  - Extended Latin letters (`Ĉ/ĉ`, `Ĕ/ĕ`, `Ĝ/ĝ`, `Ĥ/ĥ`, `Ĩ/ĩ`, `Ĵ/ĵ`, `ĸ`, `Ŀ/ŀ`, `ŉ`, `Ŏ/ŏ`, `Ŝ/ŝ`, `Ţ/ţ`, `Ŧ/ŧ`, `Ũ/ũ`, `ſ`, and Capital Sharp S `ẞ`).
  - Additional currency, Greek, and technical symbols (`₣`, `₤`, `₧`, `₺`, `₽`, `ℓ`, `℮`, `Δ`, `Ω`, `μ`, `∕`, `∙`, `ˉ`).
  - Standard ligatures (`ff`, `ffi`, `ffl`, and unencoded `f_j`).
  - Complete small-figure set: superscripts (`⁰⁵⁶⁷⁸⁹`, completing `¹²³⁴`), numerators (`zero.numr`–`nine.numr`), denominators (`zero.dnom`–`nine.dnom`), and subscripts (`zero.subs`–`nine.subs`).
- Added new OpenType `GSUB` features: `numr`, `dnom`, `subs`, and `sinf` (12 `GSUB` features total, alongside `kern` and `mark` in `GPOS` and `GDEF`).
- Added `MVAR` table to variable fonts (`stro`, `strs`, `undo`, `unds`).
- Added `STAT` table (`wght` and `ital`) across all static OTF and TTF binaries.
- Added CFF autohinting (`afdko.otfautohint` + `cffsubr`) to all 18 static OTF fonts.
- Added variable WOFF2 webfonts (`Gantari[wght].woff2`, `Gantari-Italic[wght].woff2`) alongside 18 static WOFF2 files.

### Changed
- Rebuilt from a streamlined 6-master UFO source setup (3 Upright + 3 Italic: Thin, Regular, Black) with unified kerning and full interpolation compatibility across `wght` 100–900.
- Adjusted vertical and decoration metrics: `OS/2` Typo / `hhea` ascender/descender from `950 / -250` to `900 / -300`, `usWinAscent / usWinDescent` from `976 / 261` to `920 / 300`, `underlinePosition` `-75` → `-100`, `underlineThickness` `50` → `60`, `yStrikeoutSize` `50` → `60`, and `yStrikeoutPosition` `244` → `265`.
- Updated `OS/2.achVendID` from `NONE` to `LAFT` and copyright notice to `2022-2026`.

### Fixed
- Aligned Upright and Italic advance widths on 7 previously mismatched glyphs (`period`, `periodcentered`, `eng`, `uni0237`, `bullet`, `ellipsis`, and `notequal`; now 0 mismatches).
- Removed redundant `dotlessi.1` glyph and unnecessary `U+0000` (`NULL`) / `U+000D` (`CR`) control-character mappings.
- Fixed interpolation start-point mismatches on small-figure `nine` glyphs (`nine.numr`, `ninesuperior`, `nine.dnom`, `nine.subs`).
- Validated all variable and static binaries with FontBakery (`check-universal`): 0 ERROR, 0 FATAL, 0 FAIL.

## [1.000] - 2022-06-01

### Added
- Initial public release of Gantari.
- Variable TTF fonts (`Gantari[wght].ttf`, `Gantari-Italic[wght].ttf`) supporting `wght` 100–900.
- 18 static OTF, TTF, and WOFF2 fonts (Thin to Black, Upright and Italic).
- 373 glyphs with OpenType features: `aalt`, `case`, `ccmp`, `frac`, `liga`, `locl`, `ordn`, `sups`, `kern`, `mark`, and `mkmk`.
