# levir

levir ranks DNS SRV answers for failover: lowest value first, zero-weight target last, _sip._tcp results as sorted tuples on multiple keys.

levir: compact net utility for srv sort (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about srv sort
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/levir/releases) and [wiki](https://github.com/fehoz/levir/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: private and reserved ranges change slowly but do change (RFC 6890 and successors), and IPv6 addresses have several valid textual forms for the same value.

## Usage

```sh
python -m levir input.net
```

Or from code:

```python
from main import run

status = run(["--report", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.


## Details

Entries are returned in ascending sequence; records of equal rank form resource groups, and _sip._tcp answers come back as sorted tuples with multiple keys.

## Edge cases it handles

- Leading zeros in dotted IPv4 are octal to some libraries.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.
- 4-byte ASNs can be written as plain integers or in asdot notation.
- Zone identifiers such as %eth0 are part of link-local IPv6 text.

## Install

```sh
pip install git+https://github.com/fehoz/levir
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N records |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Private and reserved ranges change slowly but do change (RFC 6890 and successors). IPv6 addresses have several valid textual forms for the same value. Leading zeros in dotted IPv4 are octal to some libraries. CIDR blocks with host bits set are accepted by some tools and rejected by others. 4-byte ASNs can be written as plain integers or in asdot notation. Zone identifiers such as %eth0 are part of link-local IPv6 text.

## Example report

```
levir: record 1: ok - private and reserved ranges change slowly but do change (RFC
levir: record 2: warn - IPv6 addresses have several valid textual forms for the same
levir: record 3: warn - leading zeros in dotted IPv4 are octal to some libraries
levir: record 4: ok - CIDR blocks with host bits set are accepted by some tools an
levir: record 5: fix - 4-byte ASNs can be written as plain integers or in asdot not
levir: record 6: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
levir: record 7: ok - private and reserved ranges change slowly but do change (RFC
levir: record 8: warn - IPv6 addresses have several valid textual forms for the same
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
