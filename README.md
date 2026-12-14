# MaciASL

**[Acidanthera](https://github.com/acidanthera/MaciASL)** maintains MaciASL, based on the [original work by phpdev32](https://sourceforge.net/projects/maciasl/). Spanish translation and review by [kaoskinkae](https://github.com/kaoskinkae).

[Release 1.6.5](https://github.com/kaoskinkae/MaciASL-Localization/releases/tag/es-1.6.5-r1) · [Download ZIP](https://github.com/kaoskinkae/MaciASL-Localization/releases/download/es-1.6.5-r1/MaciASL-1.6.5.zip) · [Instrucciones en castellano](INSTALACION.md) · [Review the proposal](https://github.com/acidanthera/MaciASL/pull/21)

This independent language pack contains five editable UTF-8 files for **MaciASL 1.6.5**. The app and compiler remain available from the maintainers. The upstream proposal is pending review. Use the separate ZIP for the current unmodified version of MaciASL.

## Installation on a test copy

1. Quit MaciASL. Keep the original application intact and duplicate it in a writable folder.
2. Extract the language pack. In Finder, right-click the duplicate and choose **Show Package Contents**.
3. Open `Contents/Resources`. Back up any existing `es.lproj` outside the app, then place the extracted folder here. Check that the path ends in `Resources/es.lproj/MainMenu.strings`.
4. Launch the test copy with Spanish as the preferred language. Check **Archivo**, **Preferencias** and **Ir a la línea**.

**Signing and rollback.** Editing a signed application can invalidate its signature. If macOS blocks it, discard the modified copy and restore the original. Keep security checks enabled. Updates can replace custom resources. Check compatibility before reapplying.

## Review notes

The original Spanish translation already covered all 210 keys. The proposed revision changes 68 values. The standalone ZIP preserves the English **Cancel** button in Jump to Line because [the 1.6.5 handler](https://github.com/acidanthera/MaciASL/blob/1.6.5/MaciASL/Document.m#L308) compares its title with a literal. The [upstream proposal](https://github.com/acidanthera/MaciASL/pull/21) localizes both the button and the comparison.

| Resource | Keys |
| --- | ---: |
| MainMenu | 164 |
| Document | 17 |
| Patch | 12 |
| SSDT | 11 |
| Localizable | 6 |

Compared with Xcode 26.5 Interface Builder exports and the English runtime strings. All keys match and the four localized XIBs compiled. These checks cover resource tables only. Text embedded in source code, compiler diagnostics and third-party components can still appear in English. Full interactive testing is pending.

[Review the editable Spanish files](es.lproj) · [Report a translation issue](https://github.com/kaoskinkae/MaciASL-Localization/issues) · [GPL v3](LICENSE.txt)

## All 15 official releases

Acidanthera releases checked December 13, 2026, oldest first. Only the 1.6.5 resources were validated. Choose the RELEASE asset on the corresponding upstream page for normal use.

| Version | Published (UTC) | Upstream package |
| --- | --- | --- |
| [1.5.1](https://github.com/acidanthera/MaciASL/releases/tag/1.5.1) | 2018-08-22 | `1.5.1.RELEASE.zip` |
| [1.5.2](https://github.com/acidanthera/MaciASL/releases/tag/1.5.2) | 2018-09-03 | `1.5.2.RELEASE.zip` |
| [1.5.3](https://github.com/acidanthera/MaciASL/releases/tag/1.5.3) | 2018-10-30 | `1.5.3.RELEASE.zip` |
| [1.5.4](https://github.com/acidanthera/MaciASL/releases/tag/1.5.4) | 2019-03-21 | `1.5.4.RELEASE.zip` |
| [1.5.5](https://github.com/acidanthera/MaciASL/releases/tag/1.5.5) | 2019-05-24 | `1.5.5.RELEASE.zip` |
| [1.5.6](https://github.com/acidanthera/MaciASL/releases/tag/1.5.6) | 2019-08-11 | `MaciASL-1.5.6-RELEASE.zip` |
| [1.5.7](https://github.com/acidanthera/MaciASL/releases/tag/1.5.7) | 2020-01-13 | `MaciASL-1.5.7-RELEASE.zip` |
| [1.5.8](https://github.com/acidanthera/MaciASL/releases/tag/1.5.8) | 2020-09-07 | `MaciASL-1.5.8-RELEASE.zip` |
| [1.5.9](https://github.com/acidanthera/MaciASL/releases/tag/1.5.9) | 2020-12-07 | `MaciASL-1.5.9-RELEASE.zip` |
| [1.6.0](https://github.com/acidanthera/MaciASL/releases/tag/1.6.0) | 2021-04-05 | `MaciASL-1.6.0-RELEASE.zip` |
| [1.6.1](https://github.com/acidanthera/MaciASL/releases/tag/1.6.1) | 2021-05-03 | `MaciASL-1.6.1-RELEASE.dmg` |
| [1.6.2](https://github.com/acidanthera/MaciASL/releases/tag/1.6.2) | 2021-09-19 | `MaciASL-1.6.2-RELEASE.dmg` |
| [1.6.3](https://github.com/acidanthera/MaciASL/releases/tag/1.6.3) | 2022-11-07 | `MaciASL-1.6.3-RELEASE.dmg` |
| [1.6.4](https://github.com/acidanthera/MaciASL/releases/tag/1.6.4) | 2023-03-06 | `MaciASL-1.6.4-RELEASE.dmg` |
| [1.6.5](https://github.com/acidanthera/MaciASL/releases/tag/1.6.5) | 2024-08-05 | `MaciASL-1.6.5-RELEASE.dmg` |

---

[![kaoskinkae · Hackintosh España](https://raw.githubusercontent.com/kaoskinkae/kaoskinkae/main/assets/signature.svg)](https://www.youtube.com/channel/UC9ZWGmlQehkUruNIhNRYwBw)
