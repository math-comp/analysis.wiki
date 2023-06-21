# Guides

- [FAQ](https://github.com/math-comp/analysis/wiki/FAQ)
- [How to release](https://github.com/math-comp/analysis/wiki/HOWTORELEASE)
- [How to document](https://github.com/math-comp/math-comp/wiki/How-to-document) (link to the MathComp wiki)
- [How to bump](https://github.com/math-comp/analysis/wiki/How-to-bump)
- [Documentation](https://github.com/math-comp/analysis#documentation) (link inside the README)

# Port to Hierarchy Builder

PR targeting master should systematically be (forward)ported to the `hierarchy-builder` branch (use `cherry-pick`, **not** rebase **nor** merge).
Any PR that is merged in the master branch should be tagged with the `TODO: HB port` label until an issue is open or a PR is submitted.
Cf https://github.com/math-comp/analysis/issues?q=label%3A%22TODO%3A+HB+port%22 for the list of PR that have to be ported.

# Meetings

## Next meeting

Date: TBD 2023-06-21 at 14:00-15:00 (Paris Time)
- video : https://jitsi.riot.im/mathcomp_analysis

## Topics for the next meeting (please edit)

- splitting
  + `topology.v` into multiple files?
    * if yes, this should maybe be thought together with an update of the documentation header
      to follow https://github.com/math-comp/math-comp/wiki/How-to-document
      (see `measure.v` for an example in MathComp-Analysis)
      (even before moving to the hiearchy-builder version)
  + `lebesgue_integral.v` into one file up-to non-negative simple functions and the rest?
- after the split of the `classical` package, what about further packages? reals? topology?
- milestone for MathComp-Analysis 1.0.0?
  + based on the hierarchy-builder branch?
- what to do with https://math-comp.github.io/analysis/?
- PR triaging:
  + https://github.com/math-comp/analysis/pull/915 (smallest filter)
  + https://github.com/math-comp/analysis/pull/939 (minor fixes and additions to `exp.v`)
  + https://github.com/math-comp/analysis/pull/950 (opam files for hierachy-builder branch)
  + https://github.com/math-comp/analysis/pull/677 (Lebesgue-Stieltjes)
- help wanted: https://github.com/math-comp/analysis/pull/917 (C1 and lipschitz)
- Check TODOs from the last meeting (https://github.com/math-comp/analysis/wiki/2023-04-20-Meeting)

## Long-standing issues

- Documentation:
  + Enrich the "How to contribute" guide (https://github.com/math-comp/analysis/blob/master/CONTRIBUTING.md)
  + how to prove that something is a `nbhs`?
    * NB: already partially addressed in [FAQ](https://github.com/math-comp/analysis/wiki/FAQ)
    * impacted by the port to Hierarchy-builder [#915](https://github.com/math-comp/analysis/pull/915)
- The merge of sequences and sums over general sets (see `esum.v` and `realsum.v`)
- Simplification of the filter layer
  + see [#300](https://github.com/math-comp/analysis/pull/300) and [#282](https://github.com/math-comp/analysis/pull/282)
  + impacted by the port to Hierarchy-builder [#915](https://github.com/math-comp/analysis/pull/915)
- Issue related to Landau:
   + typechecking in Landau notations using `derive.v`

## Summary of the last meetings

- [2023-04-20 Meeting](https://github.com/math-comp/analysis/wiki/2023-04-20-Meeting)
- [2023-02-06 Meeting](https://github.com/math-comp/analysis/wiki/2023-02-06-Meeting)
- [2022-11-22 Meeting](https://github.com/math-comp/analysis/wiki/2022-11-22-Meeting)
- [2022-09-22 Meeting](https://github.com/math-comp/analysis/wiki/2022-09-22-Meeting)
- [2022-07-27 Meeting](https://github.com/math-comp/analysis/wiki/2022-07-27-Meeting)
- [2022-04-12 Meeting](https://github.com/math-comp/analysis/wiki/2022-04-12-Meeting)
- [2022-02-24 Meeting](https://github.com/math-comp/analysis/wiki/2022-02-24-Meeting)
- [2022-01-20 Meeting](https://github.com/math-comp/analysis/wiki/2022-01-20-Meeting)
- [2021-12-16 Meeting](https://github.com/math-comp/analysis/wiki/2021-12-16-Meeting)
- [2021-09-28 Meeting](https://github.com/math-comp/analysis/wiki/2021-09-28-Meeting)
- [2021-07-22 Meeting](https://github.com/math-comp/analysis/wiki/2021-07-22-Meeting)
- [2021-06-22 Meeting](https://github.com/math-comp/analysis/wiki/2021-06-22-Meeting)
- [2021-05-27 Meeting](https://github.com/math-comp/analysis/wiki/2021-05-27-Meeting)
- [2021-03-26 Meeting](https://github.com/math-comp/analysis/wiki/2021-03-26-Meeting)
- [2021-01-26 Meeting](https://github.com/math-comp/analysis/wiki/2021-01-26-Meeting)
- [2020-12-17 Meeting](https://github.com/math-comp/analysis/wiki/2020-12-17-Meeting)
- [2020-11-05 Meeting](https://github.com/math-comp/analysis/wiki/2020-11-05-Meeting)
- [2020-09-28 Meeting](https://github.com/math-comp/analysis/wiki/2020-09-28-Meeting)
- [2020-09-04 Meeting](https://github.com/math-comp/analysis/wiki/2020-09-04-Meeting)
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
- [2019-02-27] (minutes lost?)
- [2018-12-12 Meeting](https://github.com/math-comp/analysis/wiki/2018-12-12-Meeting)
- [2018-11-08 Meeting](https://github.com/math-comp/analysis/wiki/2018-11-08-Meeting)
