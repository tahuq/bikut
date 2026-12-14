# bikut

bikut exists because reserved name on file paths kept going wrong in our scripts.

Reserved name checks for file paths (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Setup

```sh
pip install git+https://github.com/tahuq/bikut
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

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

## The problem

What goes wrong in practice: reserved names like CON and NUL cannot be files on Windows; and separately, case-insensitive file systems make Readme.md and README.md collide.

## Checks

- Windows accepts both slashes but some APIs only one.
- Path length limits differ between systems and APIs.
- Unicode file names may be stored in NFC or NFD depending on the OS.

## Common questions

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads paths incrementally, so memory use stays low.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Reserved names like CON and NUL cannot be files on Windows. Case-insensitive file systems make Readme.md and README.md collide. Windows accepts both slashes but some APIs only one. Path length limits differ between systems and APIs. Unicode file names may be stored in NFC or NFD depending on the OS. Symlinks can make two different paths point to one file.

## Example run

```
[FIXABLE] bikut path=1 reserved names like CON and NUL cannot be files on Windows
[WARN] bikut path=2 case-insensitive file systems make Readme.md and README.md c
[WARN] bikut path=3 Windows accepts both slashes but some APIs only one
[OK] bikut path=4 path length limits differ between systems and APIs
[WARN] bikut path=5 Unicode file names may be stored in NFC or NFD depending on 
[FIXABLE] bikut path=6 symlinks can make two different paths point to one file
[FIXABLE] bikut path=7 reserved names like CON and NUL cannot be files on Windows
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
