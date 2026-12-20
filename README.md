# si community themes

Themes for [si (simple ideas)](https://github.com/felipeg48/simple-ideas), the Markdown tool for decks, articles, guides, books and more. Each folder is one theme: a `theme.css` with its light and dark colours, type and looks, the fonts it needs, and a preview.

## Use one

```markdown
---
title: Launch review
theme: community:bistro
---
```

si fetches the theme when it builds (and keeps it for an hour), inlines its fonts, and the page stays one self-contained file. To pin a version, add a tag or commit: `theme: community:bistro@v1.0.0`. To keep a copy in your project instead:

```bash
si theme list --community          # every theme here, with what it is for
si theme import community:bistro   # writes themes/bistro.css, fonts included
```

Some themes are made for a page layout (`page-layout: focus | split | magazine | cards | dock`); their README says which.

## Topic themes

Colour, type and one signature look for a subject.

<table>
<tr><td align="center" width="50%"><a href="themes/bistro"><img src="themes/bistro/preview.jpg" alt="Bistro"></a><br><b>Bistro</b> · <code>community:bistro</code></td><td align="center" width="50%"><a href="themes/memoir"><img src="themes/memoir/preview.jpg" alt="Memoir"></a><br><b>Memoir</b> · <code>community:memoir</code></td></tr>
<tr><td align="center" width="50%"><a href="themes/storefront"><img src="themes/storefront/preview.jpg" alt="Storefront"></a><br><b>Storefront</b> · <code>community:storefront</code></td><td align="center" width="50%"><a href="themes/pipeline"><img src="themes/pipeline/preview.jpg" alt="Pipeline"></a><br><b>Pipeline</b> · <code>community:pipeline</code></td></tr>
<tr><td align="center" width="50%"><a href="themes/shipyard"><img src="themes/shipyard/preview.jpg" alt="Shipyard"></a><br><b>Shipyard</b> · <code>community:shipyard</code></td><td align="center" width="50%"><a href="themes/schema"><img src="themes/schema/preview.jpg" alt="Schema"></a><br><b>Schema</b> · <code>community:schema</code></td></tr>
<tr><td align="center" width="50%"><a href="themes/syntax"><img src="themes/syntax/preview.jpg" alt="Syntax"></a><br><b>Syntax</b> · <code>community:syntax</code></td><td align="center" width="50%"><a href="themes/quarterly"><img src="themes/quarterly/preview.jpg" alt="Quarterly"></a><br><b>Quarterly</b> · <code>community:quarterly</code></td></tr>
<tr><td align="center" width="50%"><a href="themes/playbill"><img src="themes/playbill/preview.jpg" alt="Playbill"></a><br><b>Playbill</b> · <code>community:playbill</code></td><td align="center" width="50%"><a href="themes/campus"><img src="themes/campus/preview.jpg" alt="Campus"></a><br><b>Campus</b> · <code>community:campus</code></td></tr>
</table>

## Lean themes with page layouts

Greys and thin lines, each made for a way of arranging a document page.

<table>
<tr><td align="center" width="50%"><a href="themes/gallery"><img src="themes/gallery/preview.jpg" alt="Gallery"></a><br><b>Gallery</b> · <code>community:gallery</code></td><td align="center" width="50%"><a href="themes/margin"><img src="themes/margin/preview.jpg" alt="Margin"></a><br><b>Margin</b> · <code>community:margin</code></td></tr>
<tr><td align="center" width="50%"><a href="themes/dossier"><img src="themes/dossier/preview.jpg" alt="Dossier"></a><br><b>Dossier</b> · <code>community:dossier</code></td><td align="center" width="50%"><a href="themes/editorial"><img src="themes/editorial/preview.jpg" alt="Editorial"></a><br><b>Editorial</b> · <code>community:editorial</code></td></tr>
<tr><td align="center" width="50%"><a href="themes/stack"><img src="themes/stack/preview.jpg" alt="Stack"></a><br><b>Stack</b> · <code>community:stack</code></td><td align="center" width="50%"><a href="themes/console"><img src="themes/console/preview.jpg" alt="Console"></a><br><b>Console</b> · <code>community:console</code></td></tr>
</table>

## Add yours

1. Make a theme: in si Studio (`si --web .`, then **New theme**), from a logo (`si theme from logo.svg`), or by editing an exported one (`si theme export bistro -o mytheme/theme.css`).
2. Check it: `si theme check themes/<name>/theme.css` must pass (no unknown tokens, text readable in light and dark).
3. Add a folder `themes/<name>/` with `theme.css`, `fonts/` (open-licensed fonts only, with their licence file), a `preview.jpg` (a slide in light and dark, 1280 px wide) and a short `README.md`, and add the theme to `index.json`.
4. Open a pull request. The check runs on every pull request.

Rules: lowercase names with dashes; no brand, company or client names, logos or trademarks; fonts under the SIL Open Font License or another open licence; colours that pass WCAG AA (si theme check tells you).

## Licence

Theme CSS: Apache License 2.0, like si. Fonts: SIL Open Font License 1.1 (see each `fonts/OFL.txt`).
