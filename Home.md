# Guides

## How to release

[How to release](https://github.com/math-comp/analysis/wiki/HOWTORELEASE)

# Meetings

## Next meeting

Date: 2020-09-04 Fri 11:00-12:00 (Paris time)

Topics (please edit):
- Priority topics:
  + TODOs from the last meeting (https://github.com/math-comp/analysis/wiki/2020-07-24-Meeting)
  + Karl raised the question of using Coq's reals with mathcomp-analysis.
    Put the following example in a FAQ (the goal was to use Boolean operators with R)?
```
From Coq Require Import Reals.

From mathcomp Require Import all_ssreflect.
From mathcomp Require Import ssralg ssrnum.

From mathcomp.analysis Require Import
boolp ereal reals posnum landau classical_sets Rstruct Rbar topology prodnormedzmodule normedtype.

Local Open Scope ring_scope.

Check (0 <= 1 :> R). (* (0 : R) <= (1 : R) : bool *)
```
- Hot topics:
  + New:
    * Banach-Steinhaus and Baire's theorems (https://github.com/tvignon/StageL3)
      - Why not a PR?
      - Btw, how to integrate Hahn-Banach (https://github.com/math-comp/analysis/pull/179) into master?
  + Follow-up about the following PRs:
    * https://github.com/math-comp/analysis/pull/180 (generalizations to `PseudoMetricNormedZmod`)
    * https://github.com/math-comp/analysis/pull/205 (difficult normedModType structure on numFieldType)
  + Integration of holomorphy theory, above the complex of real-closed
    + https://github.com/math-comp/analysis/pull/204
  + Issues related to Landau:
    * typechecking in Landau notations using `derive.v`
    * https://github.com/math-comp/analysis/issues/103 (about Landau notations)
      - (partially addressed by already-merged PR https://github.com/math-comp/analysis/pull/216)
    * https://github.com/math-comp/analysis/issues/2 (about Landau)
  + Ongoing tentative formalization of measure theory
    * https://github.com/math-comp/analysis/pull/224
    * Caratheodory's theorem wip (https://github.com/math-comp/analysis/pull/253)
      - uses hierarchy-builder
      - includes a small theory of cardinality
- Recurring topics:
  + enrich "How to contribute" guide:
    * https://github.com/math-comp/analysis/pull/197
  + branches maintenance (find and delete dead branches, etc.)
  + experience report about nix
  + what are the participants working on or willing to work on?

## Summary of the last meetings

- [2020-07-24 Meeting](https://github.com/math-comp/analysis/wiki/2020-07-24-Meeting)
- [2020-06-17 Meeting](https://github.com/math-comp/analysis/wiki/2020-06-17-Meeting)
- [2020-05-25 Meeting](https://github.com/math-comp/analysis/wiki/2020-05-25-Meeting)
- [2020-05-07 Meeting](https://github.com/math-comp/analysis/wiki/2020-05-07-Meeting)
- [2019-12-16]
- [2019-09-26]
- [2019-07-18]
- [2019-06-28]
- [2019-06-27]
- [2019-06-07]
- [2019-05-27]
- [2019-05-14]
- [2019-05-09]
- [2019-03-26 Meeting](https://github.com/math-comp/analysis/wiki/2019-03-26-Meeting)
- [2019-02-27 Meeting](https://github.com/math-comp/analysis/wiki/2019-02-27-Meeting)
- [2018-12-12 Meeting](https://github.com/math-comp/analysis/wiki/2018-12-12-Meeting)
- [2018-11-08 Meeting](https://github.com/math-comp/analysis/wiki/2018-11-08-Meeting)
