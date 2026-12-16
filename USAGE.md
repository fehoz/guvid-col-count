# Using guvid-col-count

This usage guide shows how to run guvid-col-count on CSV files, from a one-off col count check to a step in a CI job.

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
