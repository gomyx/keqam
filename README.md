# keqam

With a default limit of 2477 findings, keqam: point it at your Dockerfiles, get a list of multi report findings, nothing more.

keqam - multi report for Dockerfiles, in Python


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about multi report
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/keqam/releases) and [wiki](https://github.com/gomyx/keqam/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/keqam
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m keqam sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N instructions |
| `--format ndjson` | one JSON object per finding |

## Motivation

It is easy to assume this is solved. It is not: a .dockerignore file controls what reaches the build context, while each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## What it catches

- The latest tag is mutable and breaks reproducible builds.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- Build arguments declared before FROM are only visible to FROM lines.

## Questions

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not.

## Sample output

```
keqam [pass] instruction #1: a .dockerignore file controls what reaches the build context
keqam [repair] instruction #2: each RUN line creates a layer, so cleanup in a later line do
keqam [pass] instruction #3: the latest tag is mutable and breaks reproducible builds
keqam [repair] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
keqam [pass] instruction #5: build arguments declared before FROM are only visible to FRO
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
