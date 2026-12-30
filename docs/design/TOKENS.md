# Tokens — Consumed

- File: [Consumed](https://www.figma.com/design/9DQhGphfeBrbPN3KTEPP71/Consumed)
- Page: `Consumed` — frames Home, Films, Books, Film Selected, Book Selected, Statistics (empty)
- Extraction date: 2026-12-30 (values migrated from the inline table in `docs/design/DESIGN.md`; the
  original extraction date was not recorded)
- Tool: manual extraction from the Figma file, migrated from `docs/design/DESIGN.md`; no Figma API,
  MCP or Plugin API call was used
- Plan limitation: Figma variables are Enterprise-only, and a View seat has 20 requests per month on
  tier 1

This file owns the tokens of the active visual reference. The theme lives in
`apps/web/src/styles.scss`; values that are applied in component stylesheets point to the component
file instead. Values are in px. The rule is owned by
[`.ai-instructions/core/figma.md`](../../.ai-instructions/core/figma.md).

## Typography

| Token | Value | Use | Code |
| --- | --- | --- | --- |
| Font family | `Roboto, system-ui, sans-serif` | All text | `apps/web/src/styles.scss:33` |
| Section title | 24px, uppercase | Home, Films, Books and Statistics section headings | `apps/web/src/app/pages/home/home.scss:26`, `apps/web/src/app/pages/library/library.scss:7`, `apps/web/src/app/pages/statistics/statistics.scss:7` |
| Navigation label | 24px, uppercase; 20px below 1140px | Navbar items | `apps/web/src/app/app.scss:168`, `apps/web/src/app/app.scss:195` |
| Detail title | 48px, line-height 1.1 | Film and book title | `apps/web/src/app/pages/detail/detail.scss:60` |
| Rating number | 48px, weight 900 (`Roboto Black`) | Rating block | `apps/web/src/app/pages/detail/detail.scss:99` |
| Metadata row | 24px, line-height 36px | Detail metadata labels and values | `apps/web/src/app/pages/detail/detail.scss:75`, `apps/web/src/app/pages/detail/detail.scss:76` |
| Search input | 20px | Search bar text and placeholder | `apps/web/src/app/pages/library/library.scss:47` |
| Form label | 14px | Field labels and hints | `apps/web/src/app/components/item-form-dialog/item-form-dialog.scss:71` |

## Colour

| Token | Value | Use | Code |
| --- | --- | --- | --- |
| `--bg` | `#14181c` | Application background | `apps/web/src/styles.scss:2` |
| `--surface` | `#121416` | Search bar, side panel, rating block with no rating, notes | `apps/web/src/styles.scss:3` |
| `--chrome` | `#0f1011` | Top bar, navbar, footer | `apps/web/src/styles.scss:4` |
| `--border` | `#aeaeae` | 2px border on navbar, covers, search, dialog and notes | `apps/web/src/styles.scss:5` |
| `--accent` | `#ffe681` | Active navigation item, focus outline, primary button | `apps/web/src/styles.scss:6` |
| `--text` | `#ffffff` | Primary text | `apps/web/src/styles.scss:7` |
| `--text-muted` | `#c7c7c7` | Metadata values, empty states, rating with no rating | `apps/web/src/styles.scss:8` |
| `--text-dim` | `#d9d9d9` | Search placeholder | `apps/web/src/styles.scss:9` |
| `--rating-low` | `#b3261e` | Rating 0–2 (white text) | `apps/web/src/styles.scss:10` |
| `--rating-medium` | `#c05621` | Rating 3–5 (white text) | `apps/web/src/styles.scss:11` |
| `--rating-high` | `#ffe681` | Rating 6–8 (`#14181c` text) | `apps/web/src/styles.scss:12` |
| `--rating-top` | `#18831c` | Rating 9–10 (white text) | `apps/web/src/styles.scss:13` |
| `--scrollbar-thumb` | `#121518` | Scrollbar thumb (transparent track) | `apps/web/src/styles.scss:14` |
| `--danger` | `#b3261e` | Destructive actions and validation summary | `apps/web/src/styles.scss:15` |

Derived colours used in code without a theme variable: `#14181c` for text on `--accent` and
`--rating-high` (`apps/web/src/app/app.scss:33`, `apps/web/src/app/pages/detail/detail.scss:115`),
`#fff` for text on `--rating-low`, `--rating-medium` and `--rating-top`
(`apps/web/src/app/pages/detail/detail.scss:105`), and `#8b8b8b` for the banner placeholder
(`apps/web/src/app/app.scss:59`).

## Shape and elevation

| Token | Value | Use | Code |
| --- | --- | --- | --- |
| Border | 2px solid `--border` | Navbar, covers, search bar, dialog, notes, form fields | `apps/web/src/app/app.scss:118`, `apps/web/src/app/pages/detail/detail.scss:21`, `apps/web/src/app/components/item-form-dialog/item-form-dialog.scss:11` |
| Corner radius | 0 | Covers, cards, navbar, search bar, dialog and form controls | No `border-radius` on those rules; the default square shape is used |
| Control outline | 2px solid `--accent`, offset 2px; 3px offset 2px on the active navigation item | Keyboard focus | `apps/web/src/styles.scss:38`, `apps/web/src/app/app.scss:148` |
| Profile photo shape | 50% circle (150px, 120px below 1140px) | Header profile photo | `apps/web/src/app/app.scss:101`, `apps/web/src/app/app.scss:186` |
| Scrollbar | 6px, thumb radius 999px | Scrollbar | `apps/web/src/styles.scss:48`, `apps/web/src/styles.scss:58` |
| Dialog backdrop | `rgb(0 0 0 / 60%)` | Modal backdrop | `apps/web/src/app/components/item-form-dialog/item-form-dialog.scss:11` |
| Elevation | none | No `box-shadow` in the theme or components; separation uses borders | No code counterpart |

## Spacing and geometry

| Token | Value | Use | Code |
| --- | --- | --- | --- |
| Reference width | 1440px; content centred at 1140px (150px margins) | Layout grid | `apps/web/src/app/app.scss:177` |
| Responsive content width | `min(1140px, calc(100% - 48px))` | All screens | `apps/web/src/app/app.scss:177`, `apps/web/src/app/app.scss:158` |
| Top bar height | 72px | Header | `apps/web/src/app/app.scss:7` |
| Banner | 1140×250px | Header profile banner | `apps/web/src/app/app.scss:58` |
| Navbar | 1140×64px; first item 32px right of the photo; 64px between labels | Header navigation | `apps/web/src/app/app.scss:157`, `apps/web/src/app/app.scss:159`, `apps/web/src/app/app.scss:161` |
| Header total | 386px (72 + 250 + 64) | Stacked header without overlap | `apps/web/src/app/app.scss:7`, `apps/web/src/app/app.scss:58`, `apps/web/src/app/app.scss:159` |
| Footer height | 32px | Footer | `apps/web/src/app/app.scss:200` |
| Content top padding | 64px below the header | Main content | `apps/web/src/app/app.scss:179` |
| Profile photo | 150px; 120px below 1140px | Header profile photo | `apps/web/src/app/app.scss:90`, `apps/web/src/app/app.scss:186` |
| Responsive navigation | Photo 120px, gap 24px, label 20px, left padding 222px | Below 1140px | `apps/web/src/app/app.scss:186`, `apps/web/src/app/app.scss:190`, `apps/web/src/app/app.scss:195` |
| Home cover | 156×231px, 2px border, 16px gap, left-aligned; title 44px above the first cover | Home | `apps/web/src/app/pages/home/home.scss` |
| Library search bar | 1140×40px, 2px border | Films and Books | `apps/web/src/app/pages/library/library.scss:21`, `apps/web/src/app/pages/library/library.scss:24` |
| Library cover grid | 200px minimum column, 2px border, 35px gap | Films and Books | `apps/web/src/app/pages/library/library.scss:66`, `apps/web/src/app/pages/library/library.scss:67` |
| Detail cover | 350×518px, 2px border | Film and Book detail | `apps/web/src/app/pages/detail/detail.scss:17`, `apps/web/src/app/pages/detail/detail.scss:18` |
| Rating block | 150×72px | Detail rating | `apps/web/src/app/pages/detail/detail.scss:96`, `apps/web/src/app/pages/detail/detail.scss:97` |
| Metadata row height | 36px | Detail metadata | `apps/web/src/app/pages/detail/detail.scss:73`, `apps/web/src/app/pages/detail/detail.scss:76` |
| Side panel | 264×571px | Home right side panel, left blank by the user | No code counterpart (do not implement) |

## Icons and assets

| Item | Value | Use | Code |
| --- | --- | --- | --- |
| Search/filter icon | Inline SVG, 20×20px visual size, `viewBox="0 0 24 24"` | Library search bar | `apps/web/src/app/pages/library/library.html:13`, `apps/web/src/app/pages/library/library.scss:59` |
| Statistics charts | Inline SVG, no icon dependency | Per-type monthly bar chart | `apps/web/src/app/pages/statistics/statistics.html:50`, `apps/web/src/app/pages/statistics/statistics.html:114` |
| Icon library | None | Icons are drawn in the project | No icon package declared in any manifest |
| Font assets | No bundled font file | `Roboto` resolves from the system/fallback stack | `apps/web/src/styles.scss:33` |
| Covers, banner and profile photo | Vault files served by `media://vault/<file>` | Runtime images | `apps/desktop/src/vault-images.ts:11`, `apps/desktop/src/vault-images.ts:100`; never Figma assets |
| Figma exports | None | No Figma asset is used at runtime | No code counterpart |
