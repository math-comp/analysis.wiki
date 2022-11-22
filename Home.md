# Guides

- [FAQ](https://github.com/math-comp/analysis/wiki/FAQ)
- [How to release](https://github.com/math-comp/analysis/wiki/HOWTORELEASE)
- [How to document](https://github.com/math-comp/analysis/wiki/How-to-document)
- [Documentation](https://github.com/math-comp/analysis#documentation) (link inside the README)

# Meetings

## Next meeting

Date: 2022-11-22 at 14:00-15:00 (Paris Time)
- [mathcomp_analysis jitsi](https://jitsi.riot.im/mathcomp_analysis)

## Topics for the next meeting (please edit)

- Check TODOs from the last meeting (https://github.com/math-comp/analysis/wiki/2022-09-22-Meeting)

- PR triaging:
  + Product embedding [PR 768](https://github.com/math-comp/analysis/pull/768)
    * question about displays for the `open` predicate (see https://github.com/zstone1/analysis/pull/2/commits/0e639029ceb6ce6a6bcdf7cafd05f55c577c47a7)
  + integral of constant and generalization of `le_integral_abse` [PR 781](https://github.com/math-comp/analysis/pull/781)
  + second countable, clopen [PR 797](https://github.com/math-comp/analysis/pull/797)

- Easy PRs:
  + naming, following discussion of an issue, [PR 767](https://github.com/math-comp/analysis/pull/767)
  + add a lemma to `classical_sets.v` [PR 791](https://github.com/math-comp/analysis/pull/791)
  + fix generated sigma-algebras of extended real numbers [PR 793](https://github.com/math-comp/analysis/pull/793)
  + fix deprecated declarations [PR 798](https://github.com/math-comp/analysis/pull/798)
    * conversation over?

- One goal of this meeting: the release of MathComp-Analysis 0.6
  + [milestone](https://github.com/math-comp/analysis/milestone/20)

- RFC:
  + in a previous meeting [2022-02-24] we concluded that the complex exponential is better defined as a power series
    [PR 770](https://github.com/math-comp/analysis/pull/770) does so and prove `exp x%:C = (expR x)%:C`
    it requires undesirable type constraints (`: complex_ringType _`)
    how to tackle expD?

- progress report about measure theory?

- re-licensing to MIT following MathComp? (see https://github.com/math-comp/math-comp/wiki/Minutes-October-5-2022)

## Recurring topics

- Documentation:
  + Enrich "How to contribute" guide (https://github.com/math-comp/analysis/blob/master/CONTRIBUTING.md)
- The merge of sequences and sums over general sets (see `esum.v` and `realsum.v`)
- Older issues that might be impacted by the on-going port to Hiearchy-buider:
  + TODO: how to prove that something is a `nbhs`? (produce an issue)
    * TODO: produce an issue (NB: already partially addressed in the [FAQ](https://github.com/math-comp/analysis/wiki/FAQ))
  + Simplification of the filter layer (see PRs [#300](https://github.com/math-comp/analysis/pull/300), [#282](https://github.com/math-comp/analysis/pull/282))
- Issues related to Landau:
   + typechecking in Landau notations using `derive.v`
    * issue [#103](https://github.com/math-comp/analysis/issues/103) (Rework landau's documentation and naming convention)
      - (partially addressed by already-merged PR [#216](https://github.com/math-comp/analysis/pull/216))
    * Issue [#2](https://github.com/math-comp/analysis/issues/2) (Fix 'the_* landau notation to improve readability)

## Summary of the last meetings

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
