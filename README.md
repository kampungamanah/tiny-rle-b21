# Tiny RLE — shortest Node 22 run-length encoder

[![make.fun](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![rank](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/kampungamanah/tiny-rle-b21/rank.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![reward](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/kampungamanah/tiny-rle-b21/reward.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)

Entry for the [Tiny RLE bounty](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e): one golfed `main.ts`, 230 bytes, Node.js 22. Smallest compressed repo among entries passing every hidden test wins.

## Task

Runs once per test: read the only file in `/input` (`$MAKEFUN_INPUT_DIR` when set), write the same id as `.out` in `/output` (`$MAKEFUN_OUTPUT_DIR`). Input line 1 is `T` (1–100), then `T` lines of `A`–`Z` (1–10,000 chars). Output each line run-length encoded as `<count><char>` per maximal run: `AAABBC` → `3A2B1C`, 10,000 `Z`s → `10000Z`. Runs never cross lines.

## Readable version

```js
const fs = require('fs');
const inputDir = process.env.MAKEFUN_INPUT_DIR || '/input';
const outputDir = process.env.MAKEFUN_OUTPUT_DIR || '/output';
const name = fs.readdirSync(inputDir)[0];
const text = fs.readFileSync(inputDir + '/' + name, 'utf8');
const body = text.slice(text.indexOf('\n') + 1);
const encoded = body.replace(/(.)\1*/g, (run) => run.length + run[0]);
fs.writeFileSync(outputDir + '/' + name.slice(0, -2) + 'out', encoded);
```

`.` never matches a newline, so breaks pass through and runs stop at line ends.

## Golfed (230 bytes)

```js
f=require('fs'),{MAKEFUN_INPUT_DIR:i='/input',MAKEFUN_OUTPUT_DIR:o='/output'}=process.env,[n]=f.readdirSync(i),f.writeFileSync(o+'/'+n.slice(0,-2)+'out',(f.readFileSync(i+'/'+n)+'').replace(/\d+\n|(.)\1*/g,(m,c)=>c?m.length+c:''))
```

- One comma expression, one-letter sloppy-mode globals under CommonJS `require`.
- Both env fallbacks in a single `process.env` destructuring with defaults.
- `[n]=f.readdirSync(i)`; `n.slice(0,-2)+'out'` maps `f01.in` → `f01.out`.
- `Buffer` coerced with `+''` instead of `'utf8'`.
- T-strip + encode merged into one replace, `/\d+\n|(.)\1*/g`: digits occur only in the T line, so `\d+\n` eats it and the callback returns `''` (capture `c` undefined); each run `(.)\1*` becomes `m.length+c`; newlines match neither side and survive.

## Size

`main.ts` = 230 raw bytes (`wc -c`). Ranking uses make.fun's compressed size of all repo files and names, so README (this file), LICENSE (29 B), and `.makefun/owner.json` (57 B) count as well.

## Tests

- 3/3 public examples byte-identical (`ex1-brief`, `p1-runs`, `p2-big`); repeat `p2-big` runs give the same SHA-256 as the reference.
- Fuzz vs a plain loop encoder: 60 files, 3,063 lines (single letters, 10,000-runs, alternating runs, T≤100) — all identical.
- `p2-big` ≈1 s locally incl. Node startup; cap is 5 s per test.
