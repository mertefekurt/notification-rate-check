# notification-rate-check

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check notification-rate-check`. This repository is archived.

Audit notification plans for rate limits, quiet hours, and opt-out controls.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `no-rate-limit` | high | Rate limit missing | Define max notifications |
| `missing-quiet-hours` | medium | Quiet hours missing | Respect local quiet hours |
| `missing-optout` | low | Opt-out missing | Provide opt-out control |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/notification-rate-check.git
cd notification-rate-check
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
push alerts rate_limit none quiet_hours missing optout none
```

```bash
notification-rate-check examples/sample.txt
```

```text
# notification-rate-check report

risk level: **high**
score: `9`
records scanned: `1`

## Findings

- **high** `no-rate-limit` in `line:1`: rate limit missing
  - recommendation: define max notifications
- **medium** `missing-quiet-hours` in `line:1`: quiet hours missing
  - recommendation: respect local quiet hours
- **low** `missing-optout` in `line:1`: opt-out missing
  - recommendation: provide opt-out control
```

A record that passes every check looks like this:

```text
push alerts rate_limit 3/day quiet_hours enabled optout supported
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/notification_rate_check/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
