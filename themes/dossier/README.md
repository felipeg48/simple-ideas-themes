# Dossier

A case file: a grey folder panel with a tab, condensed headings, mono labels.

![Dossier, light and dark](preview.jpg)

```markdown
---
title: My talk
theme: community:dossier
---
```

It is made for `page-layout: split`: add that line to a document's front matter (or `page-layout: split` in `si.conf`).

Pin a version with `theme: community:dossier@v1.0.0`, or keep a copy beside your files with `si theme import community:dossier` (it lands in `themes/dossier.css` with its fonts inlined).

Files: `theme.css` (tokens for light and dark, then the looks), `fonts/` (latin subsets under the SIL Open Font License, see `fonts/OFL.txt`).
