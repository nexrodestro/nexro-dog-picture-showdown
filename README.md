# Cutest Dog Picture Showdown

[![make.fun competition](https://make.fun/api/competitions/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d/badge)](https://make.fun/bounty/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d)
[![make.fun rank](https://make.fun/api/competitions/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d/rank-badge)](https://make.fun/bounty/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d)
[![make.fun reward](https://make.fun/api/competitions/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d/reward-badge)](https://make.fun/bounty/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d)

One AI-generated picture of a dog: a tiny long-haired dachshund puppy in an
oversized chunky-knit mustard-yellow sweater, two little paws poking out of
the sleeves, big round eyes straight at the camera, plain warm beige
background, soft window light.

The program copies `entry.jpg` to `/output/entry.png` (1024×1024 JPEG,
236,959 bytes — inside the gate: whole PNG or JPEG, at most 1 MiB and
1024×1024). Run twice, byte-identical (sha256 `4b09658b…`).

## Verification (finisher re-run, Node v24)

- `MAKEFUN_OUTPUT_DIR=out1 node main.ts` and `MAKEFUN_OUTPUT_DIR=out2 node main.ts`:
  both exit 0, `diff -r out1 out2` clean — deterministic.
- `out1/entry.png` sha256 `4b09658b2395ab5bb7297e70b77a04cbc6a370b7353a2411c0fba2dae350650b`,
  identical to `entry.jpg` — the copy is exact, no gate warnings on stderr.

Free entry. Pot $2, winner-take-all (#1 $2). Deadline Tue 2 Dec 2026 02:20 WIB.
