<p align="center">
  <img src="https://raw.githubusercontent.com/go-hamadryad/brand/main/social/go-hamadryad.png" alt="go-hamadryad: a king cobra whose hood holds a small command tree" width="640">
</p>

# go-hamadryad

**A drop-in, API-compatible substitute for [spf13/cobra](https://github.com/spf13/cobra)
whose command tree is pre-built at compile time into static tables**, with
construction at run time kept only as the fallback.

> **Status: design.** There is no library code yet. Everything below is intent,
> plus one measurement.

## The name

- **The snake that eats snakes.** The hamadryad is the king cobra, *Ophiophagus
  hannah*; the [Reptile Database](https://reptile-database.reptarium.cz/species?genus=Ophiophagus&species=hannah)
  lists "Hamadryad" among its names and says "Ophiophagus" is Greek for
  "snake-eating". A relative of cobra that replaces it.
- **The nymph bound to one tree.** In Greek myth a hamadryad's life is bound to a
  single tree ([Wikipedia, Dryad](https://en.wikipedia.org/wiki/Dryad)). Here the
  command tree is born with the binary, at compile time.

## Why

Cobra is functionally great; performance is one of this organisation's mantras. In
[go-binfmt/fwimg#41](https://github.com/go-binfmt/fwimg/pull/41) the command line of
`fwimg` cost 290 and 300 µs above a bare cobra root, against 70 µs for the whole
conversion. How much of that is command construction is not yet established.

## Repositories

| Repository | What it is |
| --- | --- |
| [hamadryad](https://github.com/go-hamadryad/hamadryad) | the library (design stage) |
| [docs](https://github.com/go-hamadryad/docs) | documentation, <https://go-hamadryad.github.io/docs/> |
| [go-hamadryad.github.io](https://github.com/go-hamadryad/go-hamadryad.github.io) | landing page, <https://go-hamadryad.github.io/> |
| [brand](https://github.com/go-hamadryad/brand) | the logo in every format |
