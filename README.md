# aoc26-kql
## Seeing how far I can get in Advent of Code 2026 using Kusto Query Language
Advent of Code: https://adventofcode.com/2026  
KQL Quick Reference: https://learn.microsoft.com/en-us/kusto/query/kql-quick-reference?view=microsoft-fabric

KQL is a query language for structured and unstructured data used by Microsoft Sentinel, Defender and products in the Azure suite. It features tabular, let and set statements to define, filter, join and return data precisely. I believe the difficulty of this challenge will entirely depend on how appropriate each individual challenge is to model as a data processing problem. (How many people named Anne in this list is easy, play a game of cards is hard). Despite the part 1 to part 2 changes usually being modular changes, achievable with one or two functions, this will probably be a separate query in the files instead of commenting where the part 2 code si as that will look neatest.

## Completion
- [x] Day 1
  - [x] Part 1
  - [x] Part 2 
- [x] Day 2
  - [x] Part 1
  - [x] Part 2 
- [ ] Day 3
  - [x] Part 1
  - [ ] Part 2 - Part 1 allowed for a solution based on finding the pairs of trees in rows, and comparing the pairs across rows, which a db query language can handle. Rotating for part 2 means comparing trees regardless of row/column. While I could use array_shift_left() function and the code from part 1 to bodge together a solution, it would likely be far too heavy to actually run.
- [x] Day 4
  - [x] Part 1
  - [x] Part 2
- [x] Day 5
  - [x] Part 1
  - [x] Part 2 - Used graphing in place of loops/recursion without having a query that is too heavy! yay!
- [ ] Day 6
  - [ ] Part 1 - Too much in series - KQL thrives off of parallel operations. Solution would require 40 iterations of a function in series, gets lost in optimization stage trying to map the depth
  - [ ] Part 2
