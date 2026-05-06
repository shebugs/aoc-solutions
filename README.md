# Advent of Code Solutions

Repository for storing solutions to [Advent of Code](https://adventofcode.com/), organized by year and day.

## Structure

```bash
advent-of-code/
├── .gitignore
├── README.md
├── 2023/
│   └── day01/
│       ├── part1.js
│       ├── part2.js
│       └── input.js
└── 2024/
    └── day01/
        ├── part1.js
        ├── part2.js
        └── input.js
```

- `YYYY/` → Year directory
- `dayXX/` → Day directory
- `part1.js`, `part2.js` → Solutions
- `input.js` → Puzzle input as an ES module exporting the input value (ignored)

## Usage

Run with Node.js from the repository root:

```bash
node 2024/day01/part1.js
node 2024/day01/part2.js
```

## Input

Puzzle inputs are not committed, following Advent of Code guidelines.

Each input file is an ES module named `input.js` that exports the puzzle data. For example:

```js
export const input = `your input text here`;
```

To run a solution:

1. Download your personal input
2. Place it in the corresponding `dayXX/` directory as `input.js`

## Status

No puzzles solved yet.
