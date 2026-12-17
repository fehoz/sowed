# sowed

This repository holds sowed, a dependency-free Python helper that makes via sort on HTTP exchanges predictable.

sowed: compact http utility for via sort (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about via sort
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/sowed/releases) and [wiki](https://github.com/fehoz/sowed/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/sowed
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m sowed input.http
```

Or from code:

```python
from main import run

status = run(["--report", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N requests |
| `--quiet` | print nothing, only set the exit code |

## Why

The tool exists because redirects drop or keep the method depending on the status code. A related trap is that header names are case-insensitive but some proxies still mangle them.

## Edge cases it handles

- A 304 response carries no body, so validators matter.
- Vary: Origin is needed when the allowed origin depends on the request.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- A CORS preflight is only sent for non-simple methods or headers.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.


## Contributing

Small pull requests with a test case are welcome.

## Background

Redirects drop or keep the method depending on the status code. Header names are case-insensitive but some proxies still mangle them. A 304 response carries no body, so validators matter. Vary: Origin is needed when the allowed origin depends on the request. Access-Control-Allow-Origin cannot be '*' when credentials are included. A CORS preflight is only sent for non-simple methods or headers.

## Example report

```
sowed: request 1: fix - redirects drop or keep the method depending on the status co
sowed: request 2: warn - header names are case-insensitive but some proxies still man
sowed: request 3: fix - a 304 response carries no body, so validators matter
sowed: request 4: warn - Vary: Origin is needed when the allowed origin depends on th
sowed: request 5: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
sowed: request 6: fix - a CORS preflight is only sent for non-simple methods or head
sowed: request 7: warn - redirects drop or keep the method depending on the status co
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
