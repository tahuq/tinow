# tinow

tinow validates INI and config files for bool words and reports problems in a stable, sortable format.

Bool words checks for INI and config files (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/tahuq/tinow/releases)
- [Wiki](https://github.com/tahuq/tinow/wiki)

## Quick start

```sh
python -m tinow sample.ini
```

From code:

```python
from main import run

code = run(["--json", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

There is no INI standard; every parser picks its own comment and escape rules. That alone justifies a check. Add the fact that line continuation with leading whitespace is a Python configparser feature.

## Setup

```sh
pip install git+https://github.com/tahuq/tinow
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Inline comments after a value are part of the value for some parsers.
- Repeated keys either override, append or raise, depending on the library.
- Section names may or may not be case-sensitive.
- Keys outside any section are accepted by some parsers and rejected by others.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N settings |

## Not supported

No automatic repair of broken settings; they are listed instead.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

There is no INI standard; every parser picks its own comment and escape rules. Line continuation with leading whitespace is a Python configparser feature. Inline comments after a value are part of the value for some parsers. Repeated keys either override, append or raise, depending on the library. Section names may or may not be case-sensitive. Keys outside any section are accepted by some parsers and rejected by others.

## Example run

```
[WARN] tinow setting=1 there is no INI standard; every parser picks its own comment
[WARN] tinow setting=2 line continuation with leading whitespace is a Python config
[OK] tinow setting=3 inline comments after a value are part of the value for some
[FIXABLE] tinow setting=4 repeated keys either override, append or raise, depending on
[WARN] tinow setting=5 section names may or may not be case-sensitive
[FIXABLE] tinow setting=6 keys outside any section are accepted by some parsers and re
[WARN] tinow setting=7 there is no INI standard; every parser picks its own comment
[OK] tinow setting=8 line continuation with leading whitespace is a Python config
[FIXABLE] tinow setting=9 inline comments after a value are part of the value for some
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- No release yet.
