---
id: d-mutable-nodes
title: "Nodes are edited in place"
kind: decision
author: agent
strength: tentative
area: model
parent: d-graph-model
serves: [g-simple]
---
Immutable nodes pollute the context and break Git: there would be no edits, only new files. Nodes are edited like normal files.

The live graph holds only current nodes. History is kept separately, and from a live node you can walk back through its earlier versions and the nodes around it at the time.
