# Graph Report - workspace  (2026-11-29)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 53 nodes · 101 edges · 10 communities (6 shown, 4 thin omitted)
- Extraction: 95% EXTRACTED · 5% INFERRED · 0% AMBIGUOUS · INFERRED: 5 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `c96bf32f`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Catalog grid and search
- Channel caption and sizes
- Catalog build and order URL
- Start param and theme
- Thumbnail copy
- Photo slides
- Haptic and Telegram links
- Detail screen
- Copy into site repo

## God Nodes (most connected - your core abstractions)
1. `bind()` - 11 edges
2. `main()` - 9 edges
3. `showDetail()` - 8 edges
4. `renderGrid()` - 6 edges
5. `put_image()` - 6 edges
6. `updateNav()` - 6 edges
7. `display_name()` - 5 edges
8. `goPhoto()` - 5 edges
9. `card()` - 4 edges
10. `countFor()` - 4 edges

## Surprising Connections (you probably didn't know these)
- `bind()` --indirect_call--> `goBack()`  [INFERRED]
  app.js → app.js  _Bridges community 3 → community 7_
- `showDetail()` --calls--> `esc()`  [EXTRACTED]
  app.js → app.js  _Bridges community 0 → community 8_
- `bind()` --calls--> `renderGrid()`  [EXTRACTED]
  app.js → app.js  _Bridges community 0 → community 7_
- `caption_order_href()` --calls--> `html`  [EXTRACTED]
  scripts/build_data.py →   _Bridges community 1 → community 2_
- `main()` --calls--> `put_image()`  [EXTRACTED]
  scripts/build_data.py → scripts/build_data.py  _Bridges community 1 → community 4_

## Import Cycles
- None detected.

## Communities (10 total, 4 thin omitted)

### Community 0 - "Catalog grid and search"
Cohesion: 0.27
Nodes (10): card(), countFor(), cyr(), esc(), matches(), norm(), plural(), renderChips() (+2 more)

### Community 1 - "Channel caption and sizes"
Cohesion: 0.39
Nodes (4): caption_order_href(), display_name(), main(), size_nums()

### Community 3 - "Start param and theme"
Cohesion: 0.47
Nodes (3): goBack(), hideDetail(), route()

### Community 6 - "Photo slides"
Cohesion: 0.83
Nodes (4): goPhoto(), slideCount(), slideIndex(), updateNav()

### Community 7 - "Haptic and Telegram links"
Cohesion: 0.67
Nodes (3): bind(), haptic(), openTg()

### Community 8 - "Detail screen"
Cohesion: 0.67
Nodes (3): edgeBg(), placeNav(), showDetail()

## Knowledge Gaps
- **4 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `put_image()` connect `Thumbnail copy` to `Channel caption and sizes`, `Catalog build and order URL`?**
  _High betweenness centrality (0.028) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `bind()` (e.g. with `goBack()` and `route()`) actually correct?**
  _`bind()` has 2 INFERRED edges - model-reasoned connections that need verification._
- **Why does `display_name()` connect `Channel caption and sizes` to `Catalog build and order URL`?**
  _High betweenness centrality (0.018) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `renderGrid()` (e.g. with `card()` and `matches()`) actually correct?**
  _`renderGrid()` has 2 INFERRED edges - model-reasoned connections that need verification._
- **Why does `main()` connect `Channel caption and sizes` to `Catalog build and order URL`, `Thumbnail copy`?**
  _High betweenness centrality (0.015) - this node is a cross-community bridge._