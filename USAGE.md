# Using zuvug

This usage guide shows how to run zuvug on CSV files, from a one-off row lint check to a step in a CI job.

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

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N rows |
| `--report json` | print findings as one JSON object per line |
