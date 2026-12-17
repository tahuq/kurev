# Using kurev

This usage guide shows how to run kurev on media types, from a one-off multipart summary check to a step in a CI job.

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
