---
id: d-yaml-nodes
title: "Nodes are Markdown with YAML frontmatter"
kind: decision
author: agent
strength: tentative
area: format
parent: d-spec-is-intent
serves: [g-readable-without-client]
informed_by: [r-yaml-vs-toml, r-format-prototypes]
---
Of the prototypes, one node per file with YAML frontmatter made the most sense. Metadata and links go in the frontmatter; the statement and reasoning go in the body.
