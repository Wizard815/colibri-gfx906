# HANDOFF: colibri-gfx906

State on 2026-12-24.

## What this is

Fork of JustVugg/colibri, a CPU-first C engine that streams the experts of very large MoE models from disk. There is no fork-only code. gfx906 is in the Makefile's `NO_WMMA_ARCHS`. Default branch: `main`.

## State

- `main` = `3359aa030`, synced to upstream v2.4.0 (`3f367b9b`) on 2026-12-12. It was 0 commits behind on 2026-12-20. No open pull requests.
- **The HIP tier has never been run on an MI50.** It was only compiled for gfx906 against ROCm 7.1.

## Next tasks, in order

1. `cd c && make hip-test HIP=1 HIP_ARCH=gfx906`. All tests must pass.
2. `make HIP=1 HIP_ARCH=gfx906`, then run a model with `--gpu` and compare with the CPU tier: coherent output and higher t/s.
3. Later syncs should be plain merges. Use a merge commit.

## Worth knowing

It is for running a model far too big for VRAM and RAM at all, slowly. It is not a serving engine, so treat it as low priority.

No IP addresses, server paths or tokens in this public repo.
