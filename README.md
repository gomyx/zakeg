# zakeg

zakeg is a command-line checker that scans CSV files for rows with the wrong number of fields and prints one line per problem.

Compares every CSV row's field count with the header row and reports the rows that differ.

## Install

```sh
git clone https://github.com/gomyx/zakeg
cd zakeg
```

It needs Python 3.10 or newer and nothing else: the whole tool is `main.py`.

## Usage

```sh
python3 main.py sample.csv
```

Pass several files at once, or `-` to read standard input. From your own code:

```python
from main import check

with open("sample.csv", encoding="utf-8") as f:
    for line, message in check(f.read()):
        print(line, message)
```

## What it checks

- A row with more or fewer fields than the header row.
- Quoted fields may contain commas and newlines; the line reported is where the row ends.
- Blank lines are skipped rather than counted as rows with zero fields.

## Options

| Option | Effect |
|---|---|
| `--json` | print one JSON object per finding |
| `--quiet` | print nothing; only set the exit status |
| `--max N` | stop after N findings |

## Example

Running it on the `sample.csv` file in this repository prints:

```text
sample.csv:4: 3 fields, header has 4
sample.csv:5: 5 fields, header has 4
```

## Exit status

`0` when nothing is found, `1` when there are findings, `2` when a file cannot be read.

## Use in CI

Run `python3 main.py <files>` as a build step. The job fails when zakeg finds rows with the wrong number of fields in your CSV files, and the log shows each file and line. Add `--json` if another tool reads the output.

## Design

- Findings are sorted by line, so two runs over the same input print the same report.
- Findings go to standard output and errors to standard error.
- No network access, no configuration file and no dependencies; flags only.

## FAQ

**Does it change my files?**
No. zakeg only reads its input and never writes to it.

**Can it check many files at once?**
Yes. Pass them all on the command line; the exit status covers the whole run.

## Background

RFC 4180 is followed loosely, and quoted newlines inside fields are common in exports. A stray unquoted comma in a free-text column shifts every later field one place to the right. Spreadsheet exports often drop empty trailing columns, which changes the field count per row. Database bulk loaders usually reject the whole file on the first ragged row, far from the cause.

## Limitations

It assumes a comma delimiter and does not guess other dialects.

## License

MIT. See [LICENSE](LICENSE).
