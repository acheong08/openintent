---
id: d-three-layers
title: "Intent, knowledge, and provenance are separate"
kind: decision
author: agent
strength: tentative
area: model
parent: d-graph-model
serves: [g-trace-origin, g-private]
informed_by: [r-raw-provenance]
---
Human decisions don't appear out of nowhere: prompts, responses, and documents go into them. Intent is what was decided. Research is what was learned and is cited by decisions. Provenance is the raw prompts and sessions behind the research. Only the first two belong in the project repository.
