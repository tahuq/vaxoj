# vaxoj

Lint-style sec order checks for INI and config files, implemented in Python with zero dependencies.

Sec order checks for INI and config files (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Setup

```sh
pip install git+https://github.com/tahuq/vaxoj
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m vaxoj sample.ini
```

From code:

```python
from main import run

code = run(["--apply", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N settings |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |

## The problem

Edge cases drive this project. Example one: inline comments after a value are part of the value for some parsers. Example two: keys outside any section are accepted by some parsers and rejected by others.

## Checks

- There is no INI standard; every parser picks its own comment and escape rules.
- Line continuation with leading whitespace is a Python configparser feature.
- Section names may or may not be case-sensitive.
- Repeated keys either override, append or raise, depending on the library.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads settings incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Inline comments after a value are part of the value for some parsers. Keys outside any section are accepted by some parsers and rejected by others. There is no INI standard; every parser picks its own comment and escape rules. Line continuation with leading whitespace is a Python configparser feature. Section names may or may not be case-sensitive. Repeated keys either override, append or raise, depending on the library.

## Example run

```
[FIXABLE] vaxoj setting=1 inline comments after a value are part of the value for some
[OK] vaxoj setting=2 keys outside any section are accepted by some parsers and re
[FIXABLE] vaxoj setting=3 there is no INI standard; every parser picks its own comment
[FIXABLE] vaxoj setting=4 line continuation with leading whitespace is a Python config
[FIXABLE] vaxoj setting=5 section names may or may not be case-sensitive
[FIXABLE] vaxoj setting=6 repeated keys either override, append or raise, depending on
[OK] vaxoj setting=7 inline comments after a value are part of the value for some
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
