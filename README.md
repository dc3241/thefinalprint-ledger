# The Final Print: call log fingerprints

Every call The Final Print grades is written to an append-only log. Once a night, a SHA-256 fingerprint of that whole log is committed here. Because Git history is public and timestamped, nobody (including us) can quietly edit, delete or backdate a call without the fingerprints stopping matching.

## What's in here

```
log/<year>/<date>.txt      the full call log as it stood that night (one line per record)
log/<year>/<date>.sha256   the SHA-256 of that log
```

Dates are US Eastern trading dates. The job runs every day, weekends included.

## How to check it yourself

1. Download a night's `.txt` file.
2. Hash it without its final newline and compare with the `.sha256` file:

```sh
head -c -1 log/2026/2026-12-16.txt | sha256sum   # Linux
# macOS: python3 -c "import hashlib,sys;print(hashlib.sha256(open(sys.argv[1],'rb').read().rstrip(b'\n')).hexdigest())" log/2026/2026-12-16.txt
cat log/2026/2026-12-16.sha256
```

3. To check nothing was rewritten, compare two nights: every line in the earlier file must still appear, unchanged and in the same order, in the later one. Corrections never edit a line. They add a new `L` (changelog) line that says what changed and why.

## Line format

Fields are separated by `|`. Timestamps are UTC.

- `C` a call: number, id, source, security, ticker, direction, time it went public, channel, show, filing, eligibility, repeat-of, backfilled flag, MD5 of the quote.
- `L` a changelog entry: id, time, kind, call, field, old value, new value, MD5 of the reason.
- `X` a call being closed out: id, call, reason, time made public, closing call, MD5 of the quote, evidence link, MD5 of the note.

Quotes and notes are stored as MD5 hashes so the full text can live on the site while the log still locks it in.

## Methodology

How calls are logged and graded is published at The Final Print. This repo is the receipt that the log underneath hasn't moved.

The Final Print is a publisher, not an investment adviser. Nothing here is investment advice.
