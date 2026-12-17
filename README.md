# Fastest CSV Dedupe Sprint in Node

[![make.fun · u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96](https://make.fun/badge/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96.svg)](https://make.fun/bounty/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96)
[![rank](https://make.fun/badge/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96/Kkajasd/csv-dedupe-20261217/rank.svg)](https://make.fun/bounty/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96)
[![reward](https://make.fun/badge/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96/Kkajasd/csv-dedupe-20261217/reward.svg)](https://make.fun/bounty/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96)

A short Node program (`main.mjs`, written to `/output/entry.txt`) that
deduplicates a CSV file in one pass: header printed once unchanged,
exact duplicate data rows removed keeping the first occurrence in
original order, rows compared as whole lines, a single trailing empty
line ignored, and every output line ending in a newline. It scans with
`indexOf` instead of building a `split()` array and does one `Set`
lookup per row, so it runs in O(n) time.

## Run

Requires Node.js (standard library only, no dependencies):

```sh
node main.ts
```

This writes the dedupe program to `/output/entry.txt` (UTF-8, under the
1000-character cap). The program itself reads `/input/<id>.in` and
writes the deduplicated CSV to `/output/<id>.out`.

---
Built for [make.fun](https://make.fun/?ref=kaka-aja) — entry by @kaka-aja.
