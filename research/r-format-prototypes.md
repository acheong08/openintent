---
id: r-format-prototypes
title: "Three format prototypes compared"
kind: research
author: agent
area: format
---
The same slice of a project written three ways:

- Prose documents per concern: lowest ceremony, but anchors drift and one diff changes several decisions.
- One node per file with YAML frontmatter: most structure, easiest to lint and link, many small files, and links are tedious to write by hand.
- One outline per concern: the tree is visible without tooling, but files grow and diffs move.

The second was preferred. Its main cost, writing links by hand, is for tooling to solve, not the format.
