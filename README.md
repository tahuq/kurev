# kurev

kurev validates media types for multipart summary and reports problems in a stable, sortable format.

Multipart summary checks for media types (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about multipart summary
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/kurev/releases) and [wiki](https://github.com/tahuq/kurev/wiki)

## The problem

What goes wrong in practice: type and subtype are case-insensitive, parameter values may not be; and separately, application/octet-stream is the safe default for unknown binary data.

## Setup

```sh
npm install github:tahuq/kurev
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx kurev sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N types |
| `--json` | emit a JSON array of findings |

## Checks

- Parameters like charset are part of the media type and change its meaning.
- Browsers sniff content and may ignore a declared type unless nosniff is set.
- Multipart boundaries must not appear inside any part body.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest type that shows the problem.

## Reference

Type and subtype are case-insensitive, parameter values may not be. Application/octet-stream is the safe default for unknown binary data. Parameters like charset are part of the media type and change its meaning. Browsers sniff content and may ignore a declared type unless nosniff is set. Multipart boundaries must not appear inside any part body. File extensions map to types differently across operating systems.

## Example run

```
[WARN] kurev type=1 type and subtype are case-insensitive, parameter values may 
[OK] kurev type=2 application/octet-stream is the safe default for unknown bin
[FIXABLE] kurev type=3 parameters like charset are part of the media type and chang
[WARN] kurev type=4 browsers sniff content and may ignore a declared type unless
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
