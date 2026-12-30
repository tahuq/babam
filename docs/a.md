# jutem

jutem checks log files for pid trace problems and prints a short, stable report you can diff in CI.

jutem: compact log utility for pid trace (python)


## Links

- [Releases](https://github.com/tahuq/babam/releases) and [wiki](https://github.com/tahuq/babam/wiki)

## Install

```sh
pip install git+https://github.com/tahuq/babam
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m jutem input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

## Why

Two details cause most bugs here. First, trace IDs may be hex, UUIDs or base64 depending on the tracer. Second, timestamps come in several formats in the same file once services are mixed.

## Edge cases it handles

- Log rotation can split one event across two files.
- Time zones are often implied rather than written.
- ANSI colour codes end up in files when a TTY is detected wrongly.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Small pull requests with a test case are welcome.

## Background

Trace IDs may be hex, UUIDs or base64 depending on the tracer. Timestamps come in several formats in the same file once services are mixed. Log rotation can split one event across two files. Time zones are often implied rather than written. ANSI colour codes end up in files when a TTY is detected wrongly. Multi-line stack traces break line-oriented tools.

## Example report

```
jutem: line 1: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
jutem: line 2: warn - timestamps come in several formats in the same file once ser
jutem: line 3: fix - log rotation can split one event across two files
jutem: line 4: fix - time zones are often implied rather than written
jutem: line 5: ok - ANSI colour codes end up in files when a TTY is detected wro
jutem: line 6: fix - multi-line stack traces break line-oriented tools
jutem: line 7: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
jutem: line 8: fix - timestamps come in several formats in the same file once ser
jutem: line 9: warn - log rotation can split one event across two files
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
