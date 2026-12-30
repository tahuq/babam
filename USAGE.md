# Using rumaw

This usage guide shows how to run rumaw on INI and config files, from a one-off sec scan check to a step in a CI job.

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

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
