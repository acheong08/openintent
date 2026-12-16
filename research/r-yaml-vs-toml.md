---
id: r-yaml-vs-toml
title: "YAML vs TOML for node files"
kind: research
author: agent
area: format
cites: ["https://yaml.org/spec/1.2.2/", "https://toml.io/en/v1.0.0"]
---
Question: how should an intent node carry metadata and links?

- A Markdown body keeps reasoning readable in any editor and in Git review.
- YAML frontmatter is familiar and sits well next to prose, though YAML has sharp edges around indentation and implicit typing.
- TOML is stricter, but prose bodies become awkward multi-line strings.

Recommendation: Markdown with YAML frontmatter, a small schema, and treat the encoding as replaceable.
