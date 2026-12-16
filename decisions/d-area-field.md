---
id: d-area-field
title: "Area is an optional path field"
kind: decision
author: agent
strength: tentative
area: format
parent: d-areas
serves: [g-progressive-disclosure, g-simple]
---
A node may have area: ui or area: format/lint. Areas don't need a declaration file; the set of areas is whatever nodes use. The linter checks the path format.
