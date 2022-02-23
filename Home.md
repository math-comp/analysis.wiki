# Guides

- [FAQ](https://github.com/math-comp/analysis/wiki/FAQ)
- [How to release](https://github.com/math-comp/analysis/wiki/HOWTORELEASE)
- [How to document](https://github.com/math-comp/analysis/wiki/How-to-document)
- [Documentation](https://github.com/math-comp/analysis#documentation) (link inside the README)

# Meetings

## Next meeting

Date: 2022-02-24 Thu at 14:00-15:00 (Paris Time)
- [poll](https://framadate.org/RITuiMiIjHJ9ke8g)
- [mathcomp_analysis jitsi](https://jitsi.riot.im/mathcomp_analysis)

## Topics for the next meeting (please edit)

- Check TODOs from the last meeting (https://github.com/math-comp/analysis/wiki/2022-01-20-Meeting)
- [issue 498](https://github.com/math-comp/analysis/issues/498) (wish list?)
- [issue 456](https://github.com/math-comp/analysis/issues/456) (conflict fct_ringType/Morpshim)
- new PR: [Tvs and duality theory](https://github.com/math-comp/analysis/pull/539)
- points to discuss in [#511](https://github.com/math-comp/analysis/pull/511)
  * should notations such as `%:pos` and `%:nng` be in `ring_scope`? (that would allow for similar notations in `ereal_scope` in ereal.v)
  * discuss construction of orderType on signs (c.f., commented Section Order)
- separate boolp and classical_sets (as discussed in https://coq.zulipchat.com/#narrow/stream/237666-math-comp-analysis/topic/boolp)
- progress report about Arzela?
  + wip [PR 545](https://github.com/math-comp/analysis/pull/545) and merged [PR 527](https://github.com/math-comp/analysis/pull/527)
- plan to merge [PR 371](https://github.com/math-comp/analysis/pull/371) (Lebesgue measure and integral)?
  + and then plan to merge [PR 543](https://github.com/math-comp/analysis/pull/543) (simplify `set_interval.v`)?
  + to be followed by [PR 541](https://github.com/math-comp/analysis/pull/541) (displays for measurables)?
  + which closes [draft PR 492](https://github.com/math-comp/analysis/pull/492) (functions and cardinality)
    and closes [PR 435](https://github.com/math-comp/analysis/pull/435) (rat is countable)?
    * which closes [draft PR 83](https://github.com/math-comp/analysis/pull/83) (WIP: Rewriting countability and finiteness)?
  + which leads to the release of 0.4?
- additions to `ereal.v`:
  + [PR 546](https://github.com/math-comp/analysis/pull/546)
  + [PR 535](https://github.com/math-comp/analysis/pull/535) (approved)
- Do you have generic lemmas about complex that could make their way to real-closed?
  + Maybe from [PR 1921](https://github.com/math-comp/analysis/pull/192/files) (holomorphy) ?
- stalled, input appreciated if any:
  + https://github.com/math-comp/analysis/pull/487
  + https://github.com/math-comp/analysis/pull/489

## Recurring topics

- Documentation:
  + Enrich "How to contribute" guide (https://github.com/math-comp/analysis/blob/master/CONTRIBUTING.md)
  + TODO: how to prove that something is a `nbhs`? (produce an issue)
    * TODO: produce an issue (NB: already partially addressed in the [FAQ](https://github.com/math-comp/analysis/wiki/FAQ))
- Integration theory (see PRs [#371](https://github.com/math-comp/analysis/pull/371), [#378](https://github.com/math-comp/analysis/pull/378))
- The merge of sequences and sums over general sets (see `csum.v` and `realsum.v`)
- Simplification of the filter layer (see PRs [#300](https://github.com/math-comp/analysis/pull/300), [#282](https://github.com/math-comp/analysis/pull/282))
- Issues related to Landau:
   + typechecking in Landau notations using `derive.v`
    * issue [#103](https://github.com/math-comp/analysis/issues/103) (Rework landau's documentation and naming convention)
      - (partially addressed by already-merged PR [#216](https://github.com/math-comp/analysis/pull/216))
    * Issue [#2](https://github.com/math-comp/analysis/issues/2) (Fix 'the_* landau notation to improve readability)

## Summary of the last meetings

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
