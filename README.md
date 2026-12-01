# Cutest Cat Picture Showdown — "The Yawn in the Too-Small Box"

Entry for the make.fun competition `u-mfnakmal-cutest-cat-picture-showdown-f9f5e429`.

## What it does

`main.ts` (Node 22, stdlib only, deterministic — no network, no randomness,
no input) writes the entry picture, `cat.png` (shipped in this repo), to
`/output/entry.png`, with a built-in self-check that it is a whole PNG of at
most 1 MiB.

## The picture

An original AI-generated picture of a tiny cream-and-ginger kitten wedged
into a cardboard box slightly too small for it, caught mid-yawn with big
round eyes looking up at the camera, in soft golden morning light. The
story in the frame is the box that doesn't fit — the kitten chose it anyway.

## Run

```sh
node main.ts
ls -l /output/entry.png
```

## License

MIT — see `LICENSE`.
