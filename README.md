# zuvug

zuvug grew out of a script I kept copying between projects to handle row lint in CSV files.

zuvug: compact csv utility for row lint (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about row lint
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/zuvug/releases) and [wiki](https://github.com/fehoz/zuvug/wiki)

## Why

The tool exists because header names often differ only in case, spaces or punctuation. A related trap is that mixed line endings appear when files are concatenated.

## Usage

```sh
python -m zuvug input.csv
```

Or from code:

```python
from main import run

status = run(["--report", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Empty trailing columns change the field count per row.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.
- Excel adds a BOM and may use semicolons in some locales.
- RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Install

```sh
pip install git+https://github.com/fehoz/zuvug
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N rows |
| `--report json` | print findings as one JSON object per line |

## Limitations

It does not try to repair every malformed row; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Header names often differ only in case, spaces or punctuation. Mixed line endings appear when files are concatenated. Empty trailing columns change the field count per row. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Excel adds a BOM and may use semicolons in some locales. RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Example report

```
zuvug: row 1: ok - header names often differ only in case, spaces or punctuatio
zuvug: row 2: warn - mixed line endings appear when files are concatenated
zuvug: row 3: ok - empty trailing columns change the field count per row
zuvug: row 4: ok - numeric-looking IDs lose leading zeros when opened in spread
zuvug: row 5: ok - Excel adds a BOM and may use semicolons in some locales
zuvug: row 6: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
zuvug: row 7: ok - header names often differ only in case, spaces or punctuatio
zuvug: row 8: fix - mixed line endings appear when files are concatenated
zuvug: row 9: warn - empty trailing columns change the field count per row
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
