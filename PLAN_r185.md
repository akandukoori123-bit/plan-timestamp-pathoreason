# Plan: rerun of the 185-tile masking set under the locked 427-tile protocol (gemma-4-31b, Friendli)

Status: written 2026-12-02, before any call of this experiment. Frozen when its sha256 is pushed to the public timestamp repo
(plan-timestamp-pathoreason). Any change after that is a dated amendment made before the first call. Results are reported whichever way
they fall. No tile name appears in this file.

## Purpose
The cited-vs-control masking effect appeared on the 319-, 427- and 281-tile sets and not on the 185-tile label-balanced set
(54 vs 47 on Cerebras; 45 vs 53 in the Friendli crossover with the original masks; 55 vs 41 with masks rebuilt from Friendli citations).
This run measures the same 185 tiles again, end to end, with the exact configuration of the 427-tile replication
(`runs/masking_ext2/PLAN.md`, `run_ext2.sh`): fresh baseline answers, fresh citations and fresh masks on the same host.

## Tiles
- The 185 test tiles of the earlier label-balanced set: the 100 tiles of `masking_cte_p1_full_k3.jsonl` plus the 85 tiles of
  `masking_abl100_k3.jsonl` not among them (95 HP, 90 SSA by majority label). Local list (never tracked): `r185_tiles.txt`, sorted by name,
  sha256 `12b6ec9cfa79be4d1702458b41bd6abdb3b8e15829464fc48bcdf09d01e72cec`.
- No replacement tiles. As in the 427 protocol, a tile with no feasible control under the mask.py rules, or no usable baseline after the
  runner's own retries, is set aside and counted.

## Method (identical to the 427-tile replication)
Host: OpenRouter `google/gemma-4-31b-it`, provider Friendli pinned, fallbacks off, host-default sampling, temperature 1.0 (the same
environment as the 281-tile run). Baseline: `cte_p1`, one call per tile (`run_experiment.py --prompt cte_p1 --full-test --reps 1`).
Masks: `mask.py --subset 3 --per-tile-seed` (the 3 cited cells covering the most tissue; disjoint area-matched control cells, tissue within
5 points), then `finalize_mask_ext.py`. Masked calls: `run_masked.py`, arms cited and tissue_matched, occlusions mean fill, Gaussian blur and
black: 1 + 6 calls per tile (about 1,300 calls). No prompt, parser, threshold, seed rule or ordering differs from the 427 run.

## Analysis (pre-specified)
1. Primary (the 427 analysis): per tile, label changes over the 3 occlusions under the cited mask minus under the control mask; exact
   two-sided sign test over tiles with a non-zero difference (ties excluded and counted); share of non-tied tiles favouring cited with a
   Wilson 95% CI. Decision: "appeared" if p < 0.05 with more tiles favouring cited; "reversed" if p < 0.05 favouring control;
   "did not appear" otherwise.
2. Flip direction (the same definitions as `flip_direction.py`, applied to every masking run): per masked call, toward = baseline wrong and
   masked label right; away = baseline right and masked label wrong; unchanged calls are not flips. For each arm: counts toward and away,
   share toward with a Wilson 95% CI, exact two-sided binomial test against 50%, the baseline error rate, and a tile-level sign test of
   toward minus away (zero-sum tiles are ties, excluded and counted).
3. Secondary, descriptive: the same sign test per occlusion, Holm across the three; agreement with the earlier 185-tile results.

## Gate and cost stop
The run starts only after this plan's commit is pushed and `ALLOW_TEST_RUN_R15` holds this file's sha256. Estimate about $0.25 at Friendli
prices (the 281-tile run cost $0.37); hard stop at $1.50 of API-reported cost. If the stop is hit, the analysis uses tiles with all 7 calls
and says how many.
