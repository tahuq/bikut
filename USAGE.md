# bikut usage

bikut exists because reserved name on file paths kept going wrong in our scripts.

```sh
python -m bikut sample.path
```

From code:

```python
from main import run

code = run(["--apply", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N paths |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
