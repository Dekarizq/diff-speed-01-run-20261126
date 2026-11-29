# Diff two texts faster — entry (simedhol)

Fast drop-in replacement for `makefun-diff` 1.0.0. `solve.js` is written
from scratch from the brief in the kit (`competition.yaml` + the vendor
header in `kit/baselines/makefun-diff/vendor/makefun-diff/index.js`); no
public diff library is used. `main.ts` is the house baseline driver,
unchanged.

## How it works

1. Tokenize exactly like the vendor (cut after every `\n`; a last line
   without `\n` is a line too) and map each distinct line to an integer id.
2. Trim the common prefix / suffix of the whole texts, exactly like the
   vendor (the vendor pairs the suffix from the back, so a doubled line at
   the very end pairs with its LAST copy in the new text).
3. Take lines occurring exactly once in each text as anchors, keep the
   intersection of their forward and backward longest increasing
   subsequences by new position, then drop anchors the vendor's
   front-driven greedy would not keep (dropping is always safe — the gap
   search re-derives the region exactly; keeping a wrong anchor is the
   only fatal error, so every filter errs on the side of dropping):
   - swap rule: an anchor is the second line of a crossing pair when a line
     before it in the old text (within 16) equals a line after it in the new
     text (4 for any line, 12 when the crossed line is unique);
   - drift-jump rule: a jump of more than 10 in (old − new) drift between
     consecutive kept anchors marks a moved-block boundary — both anchors
     next to the jump go;
   - drift-run rule: consecutive kept anchors whose drift stays within ±2
     form a run; a short run (< 25 anchors) whose drift differs by more
     than 2 from the median drift of the 25 kept anchors before the run
     AND the 25 after it is a moved block (a spike, not a step — a
     legitimate step continues for a long stretch, and gradual drift
     changes by only a few units over 25 anchors). The whole run goes.
     This replaces v1's window-5 median rule, which a block longer than
     its window defeats (the block's own anchors form the median on one
     side);
   - per-anchor median rule: a lone anchor whose drift deviates by more
     than 2 from the median drift of its 2 kept neighbours before and 2
     after it is a line the vendor drops — typically a repeated-pattern
     line (a closing brace, `---`, `#`) that happens to occur exactly
     once in each text. The drift-run rule only sees whole runs, so a
     single deviating anchor inside a run of normal drift hides from it.
   - (v3) anchor verification: a suspicious anchor (first/last kept, or
     drift jump ≥ 4 to either neighbour) is re-checked by running the
     vendor's exact Myers search on the span between its neighbouring
     kept anchors and asking whether the merged path keeps this anchor's
     line at its position; if not — or the span is too big to check
     cheaply — the anchor is dropped. Dropping is always safe.
   The gaps between kept anchors are solved by the vendor's exact Myers
   search on the whole span — the fallback the second judges asked for:
   when the filters cannot decide, the exact search decides.
3b. (v3) Repetitive-ratio fallback: when the texts are dominated by
   repeated lines (duplicate ratio > 0.45 on either side, or unique-once
   lines are < 35% of the shorter text), the anchor heuristics have no
   reliable signal, so the whole mid region is solved by the vendor's
   exact Myers search instead of the anchor pipeline. The kit generator
   sits far below these thresholds (dupRatio ~0.27), so this almost never
   fires on the scored distribution; it closes the one remaining fuzz
   failure of v2 (a block moved from the front of a repeated-heavy text).
   (v3) Swap rule now walks a doubly-linked list over the non-kept old
   positions only, instead of scanning all 16 preceding lines — same
   candidate set, same order, fewer steps in dense regions.
4. Run the vendor's exact Myers search (same furthest-point rule, same
   deletion-on-tie, same snake) only inside each gap between kept anchors,
   where D is tiny. A segment does a safe prefix trim and a suffix trim only
   while the line is globally unique (a repeated line must pair with its
   FIRST copy in the new text).
5. Emit the patch with the vendor's own hunk rules (context 3, runs at most
   6 kept lines apart share a hunk, deletions before insertions, `%` after a
   line with no final newline).

No caching between cases, no I/O, no network, no randomness.

## Local verification (this VM, Node 24; re-measured 28 Nov 2026 for v3)

- Practice set (`kit/practice`, 4 cases): **4/4 byte-identical** to
  `kit/practice/reference/expected.json` and to the vendor oracle.
- Generated realistic sets (kit's own generator, `diff-pairs.mjs`, fresh
  random seeds, vendor oracle as reference): **800/800 cases** match
  (200 sets, no failures; v2 was 852/852 across runs).
- Targeted adversarial cases (hand-built, 2,000-line texts, one per
  judge-named risk pattern: repeated block with one unique line, big block
  swap 30 lines / 800 away, gradual drift, massive 200-line insertion at
  file start, repetitive file with few unique lines, moved block 20 lines /
  1,500 away, doubled lines at end + CRLF + bare endings, adjacent swap of
  a unique line vs a repeated line, two crossing moved blocks, delete-150
  at start + insert-150 at end): **10/10**.
- Stress fuzzer (3,500 tiny cases, 20–400 lines, small vocabulary, heavy
  repeats, every generator edit kind incl. moved blocks and repeated-run
  grow/shrink, CRLF + bare-newline variants, 7 seeds × 500): **3,500/3,500
  (100%)** — the single v2 failure (case 490, seed 20261128: a block moved
  from the very front of a repeated-heavy text) now passes, closed by the
  repetitive-ratio fallback and the anchor verification.
- Determinism: two full runs through `main.ts` produce byte-identical
  `answers.json` (**PASS**).
- `grade-local --driver process`: **passed 1, cases 4/4, eligible ranked
  yes, prize yes** (Docker is unavailable in this VM, so the process
  result is advisory).
- Speed, CPU time (`process.cpuUsage`, 9 runs, median): per practice case
  **30.2 / 17.7 / 21.8 / 14.4 ms, total 84.2 ms (min 70.0 ms)**, vs the
  vendor oracle **1,350.0 ms** (**16.0×**). Interleaved A/B in one process
  (v3 vs the v2 backup): v3 71.9 ms vs v2 71.1 ms total — the v3 safety
  fixes (fallback + verification, ~+1–2 ms/case) are fully offset by the
  speed work (linked-list swap scan, hoisted median buffer), so v3 is
  no slower than v2 and strictly safer. Pace vs the live leaderboard
  (28 Nov 15:48 WIB): Top 50 is 37.1 ms, Top 10 is 9.8 ms — this entry is
  still ~2× slower than Top 50 pace, so it is not a paid-zone contender
  on speed, but it beats the house baseline by ~16× and passes the
  exactness gate on every case tested (3,500 fuzz + 800 generated +
  10 adversarial + 4 practice, zero failures). The Top 50 are all WASM
  SIMD128 / N-API AVX2 entries; no WASM/N-API toolchain exists in this
  VM, so pure JS cannot close the remaining ~2× gap.
- Bit-parallel Myers (tested, NOT used): a Hyyrö/Crochemore bit-parallel
  LCS distance over gap-sized inputs agrees with the exact Myers distance
  on 300/300 random gaps, but is **~4–23× slower** in pure JS (BigInt
  operations) than the entry's exact Myers on those gaps — and it yields
  only a distance, not the vendor's exact deletion-on-tie script, whose
  reconstruction from bitvectors is unproven. The profile also shows gap
  Myers is only ~1 ms/case of the total, so even a free bit-parallel gap
  solver could not move the total. The experiment lives in
  `work/bp-exp.mjs`.

## Files

- `solve.js` — the entry (ES module, dependency-free).
- `main.ts` — house baseline driver (unchanged).
- `LICENSE` — MIT.

## Grade-local

From `kit/`: `node cli/makefun.mjs grade-local --kit . --bot
~/workspace/makefun/diff-speed-01-run-20261126/entry/ --driver process`
(`--driver docker` is not available in this VM: `docker: command not
found`, so the process result is advisory local verification.)
