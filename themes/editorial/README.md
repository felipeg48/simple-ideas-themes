# Editorial

A feature story: a huge light italic serif title, big pull quotes, wide pictures.

![Editorial, light and dark](preview.jpg)

```markdown
---
title: My talk
theme: community:editorial
---
```

It is made for `page-layout: magazine`: add that line to a document's front matter (or `page-layout: magazine` in `si.conf`).

Pin a version with `theme: community:editorial@v1.0.0`, or keep a copy beside your files with `si theme import community:editorial` (it lands in `themes/editorial.css` with its fonts inlined).

Files: `theme.css` (tokens for light and dark, then the looks), `fonts/` (latin subsets under the SIL Open Font License, see `fonts/OFL.txt`).
