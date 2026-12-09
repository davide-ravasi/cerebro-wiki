---
id: map-mongodb
title: "MongoDB Map"
type: map
domain: databases
tags: [map, navigation, databases, mongodb]
status: evergreen
updated: 2026-12-09
---

# Purpose

Navigation for **MongoDB** notes: connection, shell, modeling, indexing, and operations. Cross-links to general database concepts.

# Core Concepts

- [[concept-mongodb-connection-string]]
- [[concept-mongosh-basics]]
- [[concept-mongodb-find-queries]]
- [[concept-mongodb-insert-operations]]
- [[concept-database-index]]

# Source Notes

- [[source-mongodb-connecting-section]]

# Progress (Node.js Developer Path)

- Done + ripasso 2026-12-09: connecting / mongosh · insert · find (`$elemMatch`, `$and`/`$or`)
- **Next:** course lesson embedding vs referencing → refresh `raw/.../lesson-05-...` → chat ripasso → promote concept

# Open Threads

- Document modeling: embedding vs referencing (concept to extract from `lesson-05-embedding-referencing.md`)
- Aggregation pipeline stages
- Indexing strategies (compound, covered, multikey)
- Replica sets and read preferences
- Sharding and shard key selection (see [[concept-partitioning]])
- Multi-document transactions (see [[concept-two-phase-locking]] and related isolation notes)

# Related Maps

- [[map-databases]]
- [[map-distributed-systems]]
