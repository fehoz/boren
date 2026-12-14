# boren

boren checks checksums and digests for token mask problems and prints a short, stable report you can diff in CI.

boren: compact hash utility for token mask (typescript)

## Docs

- [Usage guide](./USAGE.md)
- [Design notes](./DESIGN.md)

## Usage

```sh
npx boren input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: line-ending conversion changes the hash of a text file, and hex digests may be upper or lower case for the same value.

## Install

```sh
npm install github:fehoz/boren
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Truncated digests are common in UIs but weaker.
- SRI strings prefix the algorithm name, which plain digests lack.
- Base64 and base64url encodings differ in two characters and padding.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N digests |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Line-ending conversion changes the hash of a text file. Hex digests may be upper or lower case for the same value. Truncated digests are common in UIs but weaker. SRI strings prefix the algorithm name, which plain digests lack. Base64 and base64url encodings differ in two characters and padding. The same file hashed in text mode on Windows can differ.

## Example report

```
boren: digest 1: ok - line-ending conversion changes the hash of a text file
boren: digest 2: warn - hex digests may be upper or lower case for the same value
boren: digest 3: ok - truncated digests are common in UIs but weaker
boren: digest 4: warn - SRI strings prefix the algorithm name, which plain digests l
boren: digest 5: fix - base64 and base64url encodings differ in two characters and 
boren: digest 6: fix - the same file hashed in text mode on Windows can differ
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- unreleased: initial version.
