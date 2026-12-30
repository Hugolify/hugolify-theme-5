# hugolify-theme-5

Theme 5 for Hugolify: black and white, Playfair Display headings over Roboto, a header floating as a white pill over a black hero, and portrait cover cards with a flat offset shadow.

## Install

Edit `config/_default/module.yaml`.

### V2

This module carries both styling layers, so it works with either design module. Declare it **first**, before the section modules, the core theme and the styling module: its mounts have to shadow theirs (the core's call to action template, the SASS files of the section modules).

```yml
imports:
  - path: github.com/hugolify/hugolify-theme-5/v2

  # Section modules
  - path: github.com/hugolify/hugolify-theme-posts/v2

  # Core theme
  - path: github.com/hugolify/hugolify-theme/v2

  # Styling, one of the two
  - path: github.com/hugolify/hugolify-theme-design-system # CSS + design tokens
  # - path: github.com/hugolify/hugolify-theme-bootstrap   # SASS + Bootstrap 5
```

With **hugolify-theme-design-system** the theme comes from `assets/css/` and `assets/tokens/`; with **hugolify-theme-bootstrap** it comes from `assets/sass/`.

**Minimum versions:**

- hugolify-theme **v2.85.0** or later: every page opens on a dark hero through the core's `params.hero.fallback` and `params.hero.ui` (v2.81.0), and a home page without blocks shows four entries per section through `params.<section>.latest.limit` (v2.85.0)
- hugolify-theme-design-system **1.52.0** or hugolify-theme-bootstrap **v1.39.0** or later: under the hero the title of a filtered list is an h2 (hugolify-theme v2.85.0), which these versions draw like the h1
- with Bootstrap, the block themes (`ui.theme`) need hugolify-theme-bootstrap **v1.43.0** or later. The theme no longer spaces out `.block-bg` (`background: true` of v1): use `ui.theme: light`
- hugolify-theme-posts **v2.9.2** or later, if the site imports it: the title of a post is in its hero, and the heading under it keeps the metas alone, which the theme lays at the top of the right column. Older versions repeat the title there as a second h1
- hugolify-theme-persons **v2.15.0** and hugolify-theme-places **v2.8.0** or later, if the site imports them: from these versions their single-page heroes take the `params.hero.ui` theme too, older ones keep the hero's default colours
- @uncinq/css-components **1.32.0** and @uncinq/component-tokens **1.16.0** or later, in the site's `node_modules`, with the design system: the buttons read their letter-spacing (`--btn-letter-spacing`) from there. Run `npm update` in a site that installed older ones
- hugolify-theme-design-system **1.53.0** or later, with the design system: it loads the palette set by `params.palette` (hugolify-theme-palettes); older versions keep the grey and sienna defaults of @uncinq/design-tokens

Update with `hugo mod get github.com/hugolify/hugolify-theme/v2@latest` (same for the section modules).

### V1

```yml
imports:
  - path: github.com/hugolify/hugolify-theme-5
  - path: github.com/hugolify/hugolify-theme
```

**Before hugolify-theme v1.26.26:**\
Add this import in `assets/sass/main.sass`

```sass
// Theme
@import "hugolify-theme-5"
```

## Live demo

- https://theme-5-design-system--hugolify-demo.netlify.app `v2 — design system`
- https://theme-5--hugolify-demo.netlify.app/ `v1 — Bootstrap`

## Documentation

- [Hugolify documentation](https://www.hugolify.io/docs/)
- [Migration from v1 to v2](https://www.hugolify.io/docs/getting-started/migration/): what changes in a project moving to the v2 stack
- [Design modules](https://www.hugolify.io/docs/customization/design/): design system and Bootstrap compared

## Colours

With hugolify-theme-design-system, the colours come from [hugolify-theme-palettes](https://github.com/hugolify/hugolify-theme-palettes), imported by this module: **mono** by default (black and white on cool greys, pale light and neutral grounds), set in its `hugo.yml`. Another palette of the module in the site's `config/_default/params.yaml`:

```yml
palette: navy
```

The theme reads semantic colours only: the header and the logo take `--color-brand` (black in mono). The flat offset shadow of the cards (`--color-shadow-offset`) stays a theme token, a step darker than the card it sits under, whatever the palette. With hugolify-theme-bootstrap the colours stay those of the SASS variables, the palettes do not apply.

## Design tokens

The design-system layer is authored as [DTCG](https://www.designtokens.org/) token files under `assets/tokens/theme/` and compiled to custom properties with [Style Dictionary](https://styledictionary.com/):

```bash
npm install
npm run build
```

This writes `assets/css/tokens/theme/**.css` plus the `assets/css/tokens/theme.css` barrel, both committed: Hugo reads the generated CSS, never the JSON. Run it after touching any token file, and never edit the generated CSS by hand: the next build overwrites it.

These tools only build the tokens here, a site never needs them: `hugo mod npm pack` reads `package.hugo.json`, which lists no dependency, instead of `package.json`.

Hand-written CSS lives in `assets/css/theme/` and is imported by `assets/css/theme.css`. Values that are design decisions belong in a token file, not in the CSS; each token names the SASS variable it replaces.

## Releasing

Tags are `v`-prefixed (`v2.0.0`): a `/v2` module path is only resolvable from a `v2.x.y` semver tag.

```bash
npx release-it
```

## Licensing

Hugolify is free for personal or commercial projects (MIT license)
