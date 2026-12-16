# guvid-col-count

This repository holds guvid-col-count, a dependency-free Python helper that makes col count on CSV files predictable.

guvid-col-count: compact csv utility for col count (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about col count
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/guvid-col-count/releases) and [wiki](https://github.com/fehoz/guvid-col-count/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: RFC 4180 is followed loosely; quoted newlines inside fields are common, and Excel adds a BOM and may use semicolons in some locales.

## Install

```sh
pip install git+https://github.com/fehoz/guvid-col-count
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m guvid-col-count input.csv
```

Or from code:

```python
from main import run

status = run(["--fix", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N rows |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- Empty trailing columns change the field count per row.
- Header names often differ only in case, spaces or punctuation.
- Mixed line endings appear when files are concatenated.

## FAQ

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

RFC 4180 is followed loosely; quoted newlines inside fields are common. Excel adds a BOM and may use semicolons in some locales. Empty trailing columns change the field count per row. Header names often differ only in case, spaces or punctuation. Mixed line endings appear when files are concatenated. Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Example report

```
guvid-col-count: row 1: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
guvid-col-count: row 2: ok - Excel adds a BOM and may use semicolons in some locales
guvid-col-count: row 3: ok - empty trailing columns change the field count per row
guvid-col-count: row 4: fix - header names often differ only in case, spaces or punctuatio
guvid-col-count: row 5: ok - mixed line endings appear when files are concatenated
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
