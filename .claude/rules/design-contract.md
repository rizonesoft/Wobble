---
trigger: always_on
---
# Design Contract Rule

## Contract
- Authoritative UI contract: `design/SPEC.md`, `docs/specs/2026-11-15-wobble-design.md`, and reference board `design/reference/groove-board.html`.

## Tokens and icons
- Design tokens live in `design/SPEC.md` and `design/reference/groove-board.html`.
- Media, tray, and brand icons live in `assets/icons/media-cd.svg`, `assets/icons/tray-idle.svg`, and `assets/brand/wobble-icon.svg`.

## Never
- Never add raw `#RRGGBB` or `0xRRGGBB`, hardcoded `rgb()` or `ColorF`, or literal spacing, radius, or font size where a design token exists.
- Never add an inline unmanaged SVG, an emoji as an icon, or an unapproved backdrop.

## Static lint
- Run `python scripts/design-lint.py` (`strict` mode, `.conclave/design-lint.json`, enforced by `scripts/hooks/pre-commit`).

## Rendered check
- No built-app render command exists today; each surface section must build or name its own rendered check.
- Planned built-app rendering comparison: `D06 T01 §15` in `todo/06-interface/TODO-01-control-app.md`.
