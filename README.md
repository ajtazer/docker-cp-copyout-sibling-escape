# Docker `cp` copy-out sibling-directory escape

A small, self-contained proof of concept showing that a process **inside a
running container** can race a host-initiated `docker cp` *copy-out* so that a
container-controlled file is written into a host directory **next to** — but
outside of — the destination the operator actually named.

The demonstration copies a tree out of a container into `…/pulled` and ends up
planting a file under the sibling directory `…/pulled2`:

```
requested destination : /tmp/copyout-escape-poc/pulled
file actually written : /tmp/copyout-escape-poc/pulled2/marker
```

## What this is

- An operator-initiated `docker cp` copy-out that escapes the requested
  destination directory.
- A container-controlled write into a **sibling** host path the operator did
  not ask to write to.
- A race against how Docker builds the copy-out archive and how the client
  unpacks it locally.

## What this is **not**

- Not a no-interaction container breakout — a human (or script) on the host has
  to run `docker cp`.
- Not a runtime escape from an idle container.
- Not an exposure of the Docker socket or the daemon API.
- Not a kernel or memory-corruption bug.
- Not a guaranteed arbitrary-path write in every configuration. The reachable
  targets are siblings whose names share the destination's string prefix; the
  real-world impact depends on who runs the copy and where.

## Why it works

Two independent upstream behaviours line up to make the escape possible.

### 1. Containment decided by a raw string prefix

When the Docker client unpacks the copy-out archive on the host, it extracts
symlink entries and tries to keep their targets inside the chosen destination.
That containment check is, in effect, a string-prefix comparison:

```go
// conceptually:
if !strings.HasPrefix(resolvedTarget, destinationRoot) {
    return errBreakout
}
```

A prefix test has no notion of path boundaries, so two *different* directories
can satisfy it whenever one name is a textual prefix of the other:

```
destinationRoot = /tmp/copyout-escape-poc/pulled
resolvedTarget  = /tmp/copyout-escape-poc/pulled2   <-- passes HasPrefix, but is a sibling
```

`pulled2` is not inside `pulled`; it only *starts with the same characters*.
That is the core flaw this PoC leans on, which is why the destination and the
escape directory are deliberately named `pulled` and `pulled2`.

### 2. The copy-out archive is built from the live filesystem

On copy-out the daemon walks the container's **live** source tree and streams
each entry into a tar. The walk and the per-entry emission are not atomic: a
directory entry can be observed during the walk and then changed before its tar
record (and any recursion into it) is produced.

If a container process swaps a directory into a symlink in that window, the
resulting tar can contain:

1. a symlink entry, e.g. `payload/zztarget -> ../../../pulled2`, **and**
2. file entries logically beneath it, e.g. `payload/zztarget/marker`, whose
   contents were read by following that symlink inside the container.

On the host, the extractor first creates the symlink (allowed, because its
target `…/pulled2` passes the prefix check above) and then writes
`…/pulled/loot/payload/zztarget/marker` **through** the symlink — depositing the
file at `…/pulled2/marker`, outside the requested destination.

The PoC widens this race by placing thousands of alphabetically-earlier padding
files in front of the raced leaf, so the daemon's walk is still busy when the
swap fires.

## Layout

| Path | Purpose |
| --- | --- |
| `reproduce.sh` | End-to-end PoC: builds the payload container, races the swap, reports the escape. |
| `evidence/example-run.txt` | Representative output from a successful run. |
| `LICENSE` | MIT. |

## Requirements

- A reachable Docker daemon (tested against Docker Engine 29.x). The host-side
  extraction runs in the `docker` client, so the destination filesystem is
  whatever filesystem the client writes to.
- `bash`, plus the ability to pull `alpine:3.21` (override with `IMAGE=…`).
- Permission to run `docker run` / `docker exec` / `docker cp`.

> Run this only against infrastructure you own or are authorised to test. It
> creates and deletes files under a scratch directory you control.

## Reproduce

```bash
chmod +x reproduce.sh
WORK_ROOT=/tmp/copyout-escape-repro ./reproduce.sh
```

Useful knobs (all optional):

| Variable | Default | Meaning |
| --- | --- | --- |
| `WORK_ROOT` | `/tmp/copyout-escape-poc-$$` | Parent holding the destination and its sibling. |
| `IMAGE` | `alpine:3.21` | Base image for the throwaway container. |
| `PAD_COUNT` | `12000` | Padding files used to widen the race window. |

## Expected behaviour

The script sweeps a range of swap delays and stops at the first one that lands
inside the race window. A successful run ends with:

```text
success=yes
requested_destination=/tmp/copyout-escape-repro/pulled
escape_marker_path=/tmp/copyout-escape-repro/pulled2/marker
escape_marker_value=written-by-the-container-not-the-operator
observed_symlink=/tmp/copyout-escape-repro/pulled/loot/payload/zztarget -> ../../../pulled2
```

The destination the operator asked for is `…/pulled`, yet the
container-controlled `marker` file is sitting under the sibling `…/pulled2`.

The race is timing-dependent. On a quiet host one of the early delays usually
wins; on a busy host, raise `PAD_COUNT` or let the full delay sweep run.

## Cleanup

The throwaway container is removed automatically on exit. Host output is kept
under `WORK_ROOT` so you can inspect it, then delete it yourself:

```bash
rm -rf /tmp/copyout-escape-repro
```

## Hardening notes

- **Don't decide containment with `strings.HasPrefix`.** Compare resolved paths
  on path-component boundaries (or relativise and reject any result that begins
  with `..`). A boundary-aware check closes the `pulled` / `pulled2` gap.
- **Even a correct boundary check is not enough on its own**, because the symlink
  can be created and then written through within the same extraction. The robust
  design is *descriptor-rooted* extraction: open each path component relative to
  a trusted directory file descriptor (e.g. `openat2` with `RESOLVE_BENEATH`),
  and refuse to follow attacker-supplied symlinks for later entries unless the
  target is provably still inside the extraction root.
- **Operationally**, avoid running `docker cp` copy-out against containers whose
  contents are controlled by an untrusted party. Prefer copying from a stopped
  container or from an immutable snapshot when the source is not trusted.

## Disclosure & contact

This proof of concept is published for educational and defensive purposes — to
help operators reason about the trust boundary of `docker cp` and to give
maintainers a minimal, reproducible test case. See [`SECURITY.md`](SECURITY.md)
for how to report related issues.

- Author: **Anuj Rawat** ([@ajtazer](https://github.com/ajtazer))
- Project page: https://ajtazer.github.io/docker-cp-copyout-sibling-escape/

Use it only against systems you own or are authorised to test.
