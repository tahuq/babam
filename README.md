# rumaw

rumaw exists because sec scan on INI and config files kept going wrong in our scripts.

Sec scan checks for INI and config files (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/babam/releases) and [wiki](https://github.com/tahuq/babam/wiki)

## Quick start

```sh
python -m rumaw sample.ini
```

From code:

```python
from main import run

code = run(["--stop", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Repeated keys either override, append or raise, depending on the library. That alone justifies a check. Add the fact that there is no INI standard; every parser picks its own comment and escape rules.

## Setup

```sh
pip install git+https://github.com/tahuq/babam
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Inline comments after a value are part of the value for some parsers.
- Line continuation with leading whitespace is a Python configparser feature.
- Keys outside any section are accepted by some parsers and rejected by others.
- Section names may or may not be case-sensitive.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original INI and config files?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Repeated keys either override, append or raise, depending on the library. There is no INI standard; every parser picks its own comment and escape rules. Inline comments after a value are part of the value for some parsers. Line continuation with leading whitespace is a Python configparser feature. Keys outside any section are accepted by some parsers and rejected by others. Section names may or may not be case-sensitive.

## Example run

```
[FIXABLE] rumaw setting=1 repeated keys either override, append or raise, depending on
[WARN] rumaw setting=2 there is no INI standard; every parser picks its own comment
[FIXABLE] rumaw setting=3 inline comments after a value are part of the value for some
[FIXABLE] rumaw setting=4 line continuation with leading whitespace is a Python config
[FIXABLE] rumaw setting=5 keys outside any section are accepted by some parsers and re
[FIXABLE] rumaw setting=6 section names may or may not be case-sensitive
[WARN] rumaw setting=7 repeated keys either override, append or raise, depending on
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
