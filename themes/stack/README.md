# Stack

Every section a card with its big number in the corner, a pill bar of sections on top.

![Stack, light and dark](preview.jpg)

```markdown
---
title: My talk
theme: community:stack
---
```

It is made for `page-layout: cards`: add that line to a document's front matter (or `page-layout: cards` in `si.conf`).

Pin a version with `theme: community:stack@v1.0.0`, or keep a copy beside your files with `si theme import community:stack` (it lands in `themes/stack.css` with its fonts inlined).

Files: `theme.css` (tokens for light and dark, then the looks), `fonts/` (latin subsets under the SIL Open Font License, see `fonts/OFL.txt`).
