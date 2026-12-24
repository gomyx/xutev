# xutev

Small TypeScript command for magic bytes across media types, written so the output can be committed and diffed.

xutev - magic bytes for media types, in TypeScript

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Running it

```sh
npx xutev sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.mime"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Parameters like charset are part of the media type and change its meaning. On top of that, type and subtype are case-insensitive, parameter values may not be.

## Getting it

```sh
npm install github:gomyx/xutev
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Browsers sniff content and may ignore a declared type unless nosniff is set.
- File extensions map to types differently across operating systems.
- Application/octet-stream is the safe default for unknown binary data.
- Multipart boundaries must not appear inside any part body.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N types |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my media types?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing type get fixed first.

## Notes on media types

Parameters like charset are part of the media type and change its meaning. Type and subtype are case-insensitive, parameter values may not be. Browsers sniff content and may ignore a declared type unless nosniff is set. File extensions map to types differently across operating systems. Application/octet-stream is the safe default for unknown binary data. Multipart boundaries must not appear inside any part body.

## Sample output

```
xutev [pass] type #1: parameters like charset are part of the media type and chang
xutev [repair] type #2: type and subtype are case-insensitive, parameter values may 
xutev [note] type #3: browsers sniff content and may ignore a declared type unless
xutev [repair] type #4: file extensions map to types differently across operating sy
xutev [pass] type #5: application/octet-stream is the safe default for unknown bin
xutev [pass] type #6: multipart boundaries must not appear inside any part body
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- main: work in progress.
