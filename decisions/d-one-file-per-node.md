---
id: d-one-file-per-node
title: "One node is one file"
kind: decision
author: agent
strength: tentative
area: format
parent: d-yaml-nodes
serves: [g-simple]
---
Each node is its own file, so a diff touches one node and Git history per node is the file's history. Links use node IDs, not paths, so files can move.
