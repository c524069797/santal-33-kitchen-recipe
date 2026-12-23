[![make.fun · Santal 33 at the Kitchen Table](https://make.fun/badge/u-jackxyz72-santal-33-at-the-kitchen-table-a-beginner-e9e311ce.svg)](https://make.fun/bounty/u-jackxyz72-santal-33-at-the-kitchen-table-a-beginner-e9e311ce)
[![rank](https://make.fun/badge/u-jackxyz72-santal-33-at-the-kitchen-table-a-beginner-e9e311ce/c524069797/santal-33-kitchen-recipe/rank.svg)](https://make.fun/bounty/u-jackxyz72-santal-33-at-the-kitchen-table-a-beginner-e9e311ce)
[![reward](https://make.fun/badge/u-jackxyz72-santal-33-at-the-kitchen-table-a-beginner-e9e311ce/c524069797/santal-33-kitchen-recipe/reward.svg)](https://make.fun/bounty/u-jackxyz72-santal-33-at-the-kitchen-table-a-beginner-e9e311ce)

# Santal 33 at the Kitchen Table: A Beginner's Perfume Recipe

An entry for the [make.fun bounty: Santal 33 at the Kitchen Table: A Beginner's Perfume Recipe](https://make.fun/bounty/u-jackxyz72-santal-33-at-the-kitchen-table-a-beginner-e9e311ce).

The program writes one text to `/output/entry.txt`: a beginner DIY perfume recipe of at most 1000
characters, inspired by the publicly known notes of Le Labo Santal 33 — sandalwood, cardamom, iris,
violet, ambrox, leather, papyrus and cedar. It gives grams per ingredient for a 100 g batch, mixing
and maceration steps, a curing time and a patch-test safety warning.

## What the program does

`main.py` is the entrypoint, packed from the readable `engine.py` with `makefun compress`, so the
bytes the harness reads are the bytes the site's gate expects.

1. `TEXT` holds the recipe; `SHORTER` is a compact fallback with the same ingredients and steps.
2. `within_limit()` holds the gate: 1 to 1000 characters of UTF-8, not only white space, measured
   in code points.
3. `fit()` is the last resort — if a future draft runs past the cap it cuts back to the last whole
   line.
4. `write_entry()` creates `/output` if needed and writes the text as UTF-8 with one trailing
   newline. `run()` is called at module level, so the artifact exists even when the harness imports
   the file instead of running it as a script.

Two runs on the same sandbox produce byte-identical output: the recipe is a constant, and nothing
in the program reads the clock, the network or the environment.

## The recipe

- **Batch**: 20.0 g fragrance concentrate in a 100 g finished extrait-style blend (79.0 g alcohol,
  1.0 g water), written as grams per ingredient so a first-time maker can weigh it directly.
- **Subject**: every listed note has a material — sandalwood and Virginia cedarwood for the woody
  spine, ambroxan for the skin-like glow, cardamom for the bright kitchen spice, orris absolute and
  violet leaf for the powdery iris-violet heart, leather accord for the warm base, papyrus for the
  dry papery edge.
- **Method**: one beaker, stir, swirl, four weeks maceration in a dark cupboard, filter, two weeks
  cure, then a patch test before wider wear. Weigh the eight fragrance materials first so they can
  be stirred together before the alcohol and water go in; the finished batch is about 100 g.

## License

MIT. See [LICENSE](LICENSE).
