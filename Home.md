# Guides

- [FAQ](https://github.com/math-comp/analysis/wiki/FAQ)
- [How to release](https://github.com/math-comp/analysis/wiki/HOWTORELEASE)
- [How to document](https://github.com/math-comp/analysis/wiki/How-to-document)
- [Documentation](https://github.com/math-comp/analysis#documentation) (link inside the README)

# Meetings

## Next meeting

Date: 2022-07-27 at 14:00-15:00 (Paris Time)
- [mathcomp_analysis jitsi](https://jitsi.riot.im/mathcomp_analysis)

## Topics for the next meeting (please edit)

- Check TODOs from the last meeting (https://github.com/math-comp/analysis/wiki/2022-04-12-Meeting)
- splitting of ereal.v and of analysis: decide a schedule
  + classic/analysis split OPAM packages ([#600](https://github.com/math-comp/analysis/pull/600))
  + Split ereal.v in ereal.v and classical_ereal.v ([#645](https://github.com/math-comp/analysis/pull/645))
    this would allow to move ereal.v to mathcomp-algebra and use it in interval.v, simplifying it
- HB port has started [PR #698](https://github.com/math-comp/analysis/pull/698)
  + following the recent completion of the port of mathcomp to HB [PR #733](https://github.com/math-comp/math-comp/pull/733)
- FYI: coqdoc documentation still wip
  + see the current result here: https://math-comp.github.io/analysis/htmldoc_0_5_2/
  + reminder: [how to document](https://github.com/math-comp/analysis/wiki/How-to-document)
  + NB: the HB port will trigger documentation changes
- discussion: type of reals within an interval 
  + extending `signed.v` to intervals ?
    * (could be useful for `[0, 1)` intervals: https://github.com/math-comp/analysis/pull/678#issuecomment-1161335738)
  + what about this approach to "reals into `[0, 1]`":
    * [link in infotheo](https://github.com/affeldt-aist/infotheo/blob/master/lib/Reals_ext.v#L389-L535)
    * proved useful in previous work
    * we would like to introduce it in mathcomp-analysis to define, e.g., Bernoulli distributions
  + application to Banach fixpoint theorem? [PR #678](https://github.com/math-comp/analysis/pull/678)
- issue triaging:
  + issue about nix: https://github.com/math-comp/analysis/issues/699
- PR triaging:
  + about `iter`: [PR #690](https://github.com/math-comp/analysis/pull/690)
  + might need attention: [PR #674](https://github.com/math-comp/analysis/pull/674)
  + about measure theory:
    * merge [PR #706](https://github.com/math-comp/analysis/pull/706)?
    * merge [PR #705](https://github.com/math-comp/analysis/pull/705)?
    * merge [PR $636](https://github.com/math-comp/analysis/pull/636)?
    * status of [PR #672](https://github.com/math-comp/analysis/pull/672)?
    * fyi: Lebesgue-Stieljes measure [PR #677](https://github.com/math-comp/analysis/pull/677) to take the place of the Lebesgue measure
    * fyi: basics of probability is now axiom free [PR #516](https://github.com/math-comp/analysis/pull/516) but still needs work
  + still pending: [PR #487](https://github.com/math-comp/analysis/pull/487)

## Recurring topics

- Documentation:
  + Enrich "How to contribute" guide (https://github.com/math-comp/analysis/blob/master/CONTRIBUTING.md)
  + TODO: how to prove that something is a `nbhs`? (produce an issue)
    * TODO: produce an issue (NB: already partially addressed in the [FAQ](https://github.com/math-comp/analysis/wiki/FAQ))
- Integration theory
- The merge of sequences and sums over general sets (see `esum.v` and `realsum.v`)
- Simplification of the filter layer (see PRs [#300](https://github.com/math-comp/analysis/pull/300), [#282](https://github.com/math-comp/analysis/pull/282))
- Issues related to Landau:
   + typechecking in Landau notations using `derive.v`
    * issue [#103](https://github.com/math-comp/analysis/issues/103) (Rework landau's documentation and naming convention)
      - (partially addressed by already-merged PR [#216](https://github.com/math-comp/analysis/pull/216))
    * Issue [#2](https://github.com/math-comp/analysis/issues/2) (Fix 'the_* landau notation to improve readability)

## Summary of the last meetings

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
- [2019-02-27 Meeting](https://github.com/math-comp/analysis/wiki/2019-02-27-Meeting)
- [2018-12-12 Meeting](https://github.com/math-comp/analysis/wiki/2018-12-12-Meeting)
- [2018-11-08 Meeting](https://github.com/math-comp/analysis/wiki/2018-11-08-Meeting)
