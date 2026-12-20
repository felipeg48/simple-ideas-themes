# Margin

A scholar's page: a serif column, small caps, hanging section numbers, the contents tucked away.

![Margin, light and dark](preview.jpg)

```markdown
---
title: My talk
theme: community:margin
---
```

It is made for `page-layout: focus`: add that line to a document's front matter (or `page-layout: focus` in `si.conf`).

Pin a version with `theme: community:margin@v1.0.0`, or keep a copy beside your files with `si theme import community:margin` (it lands in `themes/margin.css` with its fonts inlined).

Files: `theme.css` (tokens for light and dark, then the looks), `fonts/` (latin subsets under the SIL Open Font License, see `fonts/OFL.txt`).
