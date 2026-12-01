[Get Poople](https://getpoople.com/)

# Poople daily word-ladder data

This historical snapshot covers the first 464 dated puzzles, from #1 (2025-08-15) through #464 (2026-11-21). The undated #0 is excluded. Browse the [full table](puzzles.md) or download [the JSON](puzzles.json). New daily results appear in the [Get Poople archive](https://getpoople.com/archive/).

## Reading a row

Par counts single-letter changes from the starting word to POOP. Shortest routes counts distinct word sequences that achieve par. For each move before POOP, the intermediate list includes every word on at least one shortest route. Words in adjacent lists must still differ by exactly one letter to connect. A mandatory intermediate appears on every shortest route for that puzzle. Start and destination are excluded from both intermediate fields.

## Method and source

We used the 2,398-word snapshot recorded by Get Poople. A breadth-first search out from POOP measures distance. Starting from each puzzle, we follow only edges that reduce that distance by one and add the counts of all incoming paths. A move with just one reachable word gives a mandatory intermediate. The export checks all 464 distances against the recorded official par. Results depend on the dictionary.

[Dictionary, puzzle records and solver at the source revision](https://github.com/yjyyaojunyu-droid/getpoople/tree/b7295b7a25cce1a3d1d1e32c560a737b63e76723). The original game is [Poople](https://poople.io/). You may freely cite the computed figures and tables.
