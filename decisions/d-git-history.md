---
id: d-git-history
title: "Git is the history store"
kind: decision
author: agent
strength: tentative
area: storage
parent: d-mutable-nodes
serves: [g-git-native, g-trace-origin]
---
The live graph is HEAD. A node's history is the commits that touched its file. Intent history is never rewritten: no squash merges or force-pushes. Any database is an index derived from Git.
