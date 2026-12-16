# dikod

dikod validates monetary amounts for rate convert and reports problems in a stable, sortable format.

Rate convert checks for monetary amounts (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about rate convert
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/dikod/releases) and [wiki](https://github.com/tahuq/dikod/wiki)

## The problem

Edge cases drive this project. Example one: floating-point arithmetic cannot represent most decimal cents exactly. Example two: ISO 4217 codes change when currencies are redenominated.

## Setup

```sh
pip install git+https://github.com/tahuq/dikod
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m dikod sample.money
```

From code:

```python
from main import run

code = run(["--apply", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## Checks

- Currencies have different minor units: JPY has none, KWD has three.
- A symbol like $ is shared by many currencies.
- Rounding rules (half-even vs half-up) change totals.

## Common questions

**Large inputs?**
It reads amounts incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.


## Not supported

No automatic repair of broken amounts; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Floating-point arithmetic cannot represent most decimal cents exactly. ISO 4217 codes change when currencies are redenominated. Currencies have different minor units: JPY has none, KWD has three. A symbol like $ is shared by many currencies. Rounding rules (half-even vs half-up) change totals. Splitting an amount three ways must place the leftover cent somewhere.

## Example run

```
[WARN] dikod amount=1 floating-point arithmetic cannot represent most decimal cent
[FIXABLE] dikod amount=2 ISO 4217 codes change when currencies are redenominated
[FIXABLE] dikod amount=3 currencies have different minor units: JPY has none, KWD has
[WARN] dikod amount=4 a symbol like $ is shared by many currencies
[WARN] dikod amount=5 rounding rules (half-even vs half-up) change totals
[FIXABLE] dikod amount=6 splitting an amount three ways must place the leftover cent 
[FIXABLE] dikod amount=7 floating-point arithmetic cannot represent most decimal cent
[OK] dikod amount=8 ISO 4217 codes change when currencies are redenominated
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
