<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logos/cpecontainers-lockup-horizontal-dark.png">
  <img src="logos/cpecontainers-lockup-horizontal-light.png" alt="cpecontainers, powered by ispx" width="420">
</picture>

# branding

The cpecontainers brand: the brand sheet, the logo files and the colour
and type tokens. Everything that carries the brand takes it from here.

cpecontainers is an open-source ecosystem of applications and
lightweight software for broadband CPE, powered by ispx.

## What is here

| | |
|---|---|
| `brand-sheet/` | The brand sheet, version 1.0, and crops of each of its sections |
| `logos/` | Lockups, wordmarks and icons, each for a light and a dark background |
| `tokens/` | The palette and type as CSS custom properties, JSON and a Tailwind colour object |

## Logos

Every lockup and wordmark comes in two files. `-light` has black
lettering and is for light backgrounds. `-dark` has white lettering and
is for dark ones. The red is the same in both.

| File | Use |
|---|---|
| `cpecontainers-lockup-horizontal-light.png`, `-dark.png` | The main lockup: icon, name and "powered by ispx" |
| `cpecontainers-lockup-vertical-light.png`, `-dark.png` | The same, stacked, for a square or narrow space |
| `cpecontainers-wordmark-light.png`, `-dark.png` | The lettering without the icon |
| `cpecontainers-icon-rounded-<size>.png` | The icon with rounded, transparent corners, for any background |
| `cpecontainers-icon-square-<size>.png` | The icon with its red to every edge, for an avatar a platform crops |
| `cpecontainers-favicon.ico` | 16, 32 and 48 px |
| `cpecontainers-social-card.png` | 1200 by 630, for link previews |

Rules, from the sheet:

- Use the "powered by ispx" lockup for primary brand communication,
  co-marketing and ecosystem material. Where space is short use the
  icon alone, not a lockup without that line.
- Minimum width 160 px for a lockup and 32 px for the icon. Below that
  use nothing.
- Keep clear space of one x-height of the lettering on every side.
- Do not recolour, stretch, outline or add effects.
- The name is written cpecontainers, lower case, one word.

### A logo that works in both of GitHub's themes

A page on GitHub is shown on white or on near-black depending on the
reader's theme, and a single image is wrong on one of them. Give both:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cpecontainers/branding/main/logos/cpecontainers-lockup-horizontal-dark.png">
  <img src="https://raw.githubusercontent.com/cpecontainers/branding/main/logos/cpecontainers-lockup-horizontal-light.png" alt="cpecontainers, powered by ispx" width="420">
</picture>
```

The icon needs no second file: it carries its own red field.

## Colour and type

The values printed on the sheet are canonical and are what `tokens/`
holds. Read the tokens; never sample the sheet, which is a rendered
image.

| Token | Value | Use |
|---|---|---|
| primary-500 | `#E53935` | The brand red: actions, links, accents |
| primary-600 | `#C62828` | Hover and active |
| primary-700 | `#9B1C1C` | Pressed, darkest accents |
| neutral-900 | `#111111` | Headings, the lettering |
| neutral-700 | `#333333` | Body text |
| neutral-500 | `#6B7280` | Secondary text |
| neutral-200 | `#E5E7EB` | Borders and dividers |
| neutral-0 | `#FFFFFF` | |
| success, info, warning, accent | `#22C55E`, `#2563EB`, `#F59E0B`, `#7C3AED` | Status meaning only, never decoration |

The typeface is Inter for all text: Regular 400 for body, Bold 700 for
headings, ExtraBold 800 for display.

## What to know about these files

- **The logo files are raster.** They are cut from the supplied artwork,
  which is 2172 px wide, with its transparency kept. There is no vector
  master. The largest icon is 375 px, its size in that artwork, and
  nothing here is scaled up.
- **The dark files are derived.** They are the light artwork with every
  pixel that is not red turned white. The shapes are identical.
- **The logo's red is not the palette's.** The artwork is drawn in
  `#DA211F`; the palette's red is `#E53935`. A field the square icon
  sits on uses `--cpecontainers-logo-red`. Interface red uses
  primary-500.
- **The lettering is not Inter.** The name in the logo is drawn in a
  rounded face. Do not try to set it in type: use the files.
- **The sheet's footer says May 2024.** That date came with the
  artwork and is not when the brand was made.

## Changing the brand

A change to the palette, the logo or the type updates the sheet or a
dated note here, all three token files together, and the version in
them. File names are lower case with hyphens, and an icon's size is in
its name.

The logo and the name are the project's. The rest of this repository is
licensed CC BY 4.0.
