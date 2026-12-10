# Hugo HTML5 UP Arcana

This is a [Hugo](https://gohugo.io/) port of the
[Arcana template](https://html5up.net/arcana) from
[HTML5 UP](https://html5up.net/).
Check out the [live demo](https://sec.gd/hugo/themes/arcana/).

[![Screenshot](https://raw.githubusercontent.com/half-duplex/hugo-arcana/main/images/tn.png)](https://raw.githubusercontent.com/half-duplex/hugo-arcana/main/images/screenshot.png)

## Configuration
See the exampleSite folder. The elements on the homepage are defined in
`data/homepage.yml`, where you can choose which appear and configure them.

In case of multilingual websites, you can define your homepage within
the language directory of the specific language,
e.g. `data/en/homepage.yml` for English.
If the configuration does not exist, the content in `data/homepage.yml` is used.

The mostly-empty `_index.md` files are required for marking of the active menu
item to work correctly.

You can add your own styles in your site's `assets/sass/custom.scss`, which is
included at the end of the theme's `main.scss`. To use the theme's variables
(`$palette`, ...), helper functions (`palette()`, `size()`, `font()`,
`duration()`, `misc()`) and mixins (e.g. `@include breakpoint('<=mobile')`)
there, start the file with:

```scss
@use "libs" as *;
```

To change colors and other settings, define any of `$palette`, `$size`, `$font`,
`$duration` or `$misc` in your site's `assets/sass/libs/_custom_vars.scss`.
A variable defined there replaces the theme's whole map of the same name
(see the theme's `assets/sass/libs/_vars.scss` for the defaults).
This file is loaded as a Sass module, so it can only define variables: it cannot
refer to the theme's variables or functions.

**Upgrading:** the theme now uses Sass modules instead of the deprecated
`@import`. If your site has an `assets/sass/custom.scss`:

1. Add `@use "libs" as *;` at its top if it uses anything from the theme.
2. Rename the helper functions `_palette()`, `_size()`, `_font()`,
   `_duration()` and `_misc()` to `palette()`, `size()`, `font()`,
   `duration()` and `misc()`.

Check the generated CSS afterwards: a missing `@use` line or an old function
name does **not** fail the build for functions. Sass copies unknown functions
like `palette(accent, bg)` into the CSS unchanged. Only missing mixins
fail with "Undefined mixin".

## Multilingual
Translations for template content like the contact form
are located in the `i18n` directory.
Please feel free to contribute more languages into this directory.

## Showcase
If you use this theme and would like to be listed here, add your site in a pull
request!
- [Theme Demo Site](https://sec.gd/hugo/themes/arcana/)
- [Alichampi](https://alichampi.com/)
- [Odesa Regional Organization of Red Cross Society of Ukraine](https://od.redcross.org.ua/)
- [BOMnipotent Supply Chain Security Hosting](https://www.bomnipotent.de)

## Contributing
Pull requests welcome! This is my first Hugo theme, and I expect there are some
things I've done sub-optimally.

## Thanks
I borrowed a good amount of structure and useful bits from
[hugo-html5up-alpha](https://github.com/dewittn/hugo-html5up-alpha)
