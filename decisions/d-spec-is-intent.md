---
id: d-spec-is-intent
title: "The spec describes intent, not its encoding"
kind: decision
author: agent
strength: tentative
area: model
parent: d-graph-model
serves: [g-safe-change]
---
The specification of Open Intent should say what intent is. YAML, files, and field names are specific decisions that belong beneath it, so the encoding can change without changing the definition.
