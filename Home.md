# Guides

- [FAQ](https://github.com/math-comp/analysis/wiki/FAQ)
- [Documentation](https://github.com/math-comp/analysis#documentation) (link inside the README)
  + [What's where?](https://github.com/math-comp/analysis/wiki/What's-where%3F)

- [How to contribute](https://github.com/math-comp/analysis/blob/master/CONTRIBUTING.md)
- [How to document](https://github.com/math-comp/analysis/wiki/How-to-document)

- [How to release](https://github.com/math-comp/analysis/wiki/HOWTORELEASE)
- [How to bump](https://github.com/math-comp/analysis/wiki/How-to-bump)

# Meetings

## Next meeting

Date: between 2024-06-26 (Paris Time)
- poll: https://framadate.org/S36PGAwReYjozZd1
- visio: https://jitsi.riot.im/mathcomp_analysis

### Topics (please edit) :writing_hand:

- Check TODOs from the last meeting (https://github.com/math-comp/analysis/wiki/2024-04-16-Meeting)

- News:
  + MathComp-Analysis 1.2.0 released 3 weeks ago (https://github.com/math-comp/analysis/releases/tag/1.2.0)
  + Alessandro's presentation at TYPES: https://alessandrobruni.name/papers/24-mca_proba.pdf
  + corollary to FTC1 [PR #1246](https://github.com/math-comp/analysis/pull/1246)
    * "poor man's FTC2"
    * under review

- take a decision about https://github.com/math-comp/analysis/pull/1191 (topology without pointed types)
  + Zachary cannot be here but it seems that preserving backward-compatibility is beyond our resources

- questions raised recently:
  + is it ok for us (users of the standard Coq library) to extend the `core` Hint database?
  + generalization of `{mfun _ >-> _}`? (as in [PR 672](https://github.com/math-comp/analysis/pull/672))
  + move `signed.v` and `constructive_ereal.v` to `classical`?
  + question about `patch` in [issue 1100](https://github.com/math-comp/analysis/issues/1100)
    * this is done in this PR: https://github.com/math-comp/analysis/pull/1246/
  + about the `semi_` prefix in `measure.v` [issue 1072](https://github.com/math-comp/analysis/issues/1072)

- floor, ceil, etc. subsumed by MathComp:
  + [PR 1244](https://github.com/math-comp/analysis/pull/1244)

- work in progress about `measure.v`:
  + following the introduction of sigma-rings [PR 1222](https://github.com/math-comp/analysis/pull/1222)
  + merge [PR 1251](https://github.com/math-comp/analysis/pull/1251)?
  + `setD_closed` vs. `setDI_closed` [PR 1243](https://github.com/math-comp/analysis/pull/1243)

- PR triaging:
  + merge the [Banach-Steinhaus PR](https://github.com/math-comp/analysis/pull/334)?
  + `to_set` vs. `xsection` [PR 1248](https://github.com/math-comp/analysis/issues/1248)
  + easy corollary to FTC1 [PR 1250](https://github.com/math-comp/analysis/pull/1250)
  + new Zorn's [PR 1198](https://github.com/math-comp/analysis/pull/1198) (stalled by lack of time)
  + input wanted about Lp-spaces [PR 1230](https://github.com/math-comp/analysis/pull/1230)

#### Long-standing issues

- Documentation:
  + how to prove that something is a `nbhs`?
    * NB: already partially addressed in [FAQ](https://github.com/math-comp/analysis/wiki/FAQ)
    * impacted by the port to Hierarchy-builder [#915](https://github.com/math-comp/analysis/pull/915)
- Simplification of the filter layer
  + see [#300](https://github.com/math-comp/analysis/pull/300) and [#282](https://github.com/math-comp/analysis/pull/282)
  + impacted by the port to Hierarchy-builder [#915](https://github.com/math-comp/analysis/pull/915)
- Issue related to Landau:
   + typechecking in Landau notations using `derive.v`

## Minutes

- 2024
  + [2024-04-16](https://github.com/math-comp/analysis/wiki/2024-04-16-Meeting)
  + [2024-02-09](https://github.com/math-comp/analysis/wiki/2024-02-09-Meeting)
- 2023
  + [2023-12-21](https://github.com/math-comp/analysis/wiki/2023-12-21-Meeting)
  + [2023-10-16](https://github.com/math-comp/analysis/wiki/2023-10-16-Meeting)
  + [2023-07-27](https://github.com/math-comp/analysis/wiki/2023-07-27-Meeting)
  + [2023-06-21](https://github.com/math-comp/analysis/wiki/2023-06-21-Meeting)
  + [2023-04-20](https://github.com/math-comp/analysis/wiki/2023-04-20-Meeting)
  + [2023-02-06](https://github.com/math-comp/analysis/wiki/2023-02-06-Meeting)
- 2022
  + [2022-11-22](https://github.com/math-comp/analysis/wiki/2022-11-22-Meeting)
  + [2022-09-22](https://github.com/math-comp/analysis/wiki/2022-09-22-Meeting)
  + [2022-07-27](https://github.com/math-comp/analysis/wiki/2022-07-27-Meeting)
  + [2022-04-12](https://github.com/math-comp/analysis/wiki/2022-04-12-Meeting)
  + [2022-02-24](https://github.com/math-comp/analysis/wiki/2022-02-24-Meeting)
  + [2022-01-20](https://github.com/math-comp/analysis/wiki/2022-01-20-Meeting)
- 2021
  + [2021-12-16](https://github.com/math-comp/analysis/wiki/2021-12-16-Meeting)
  + [2021-09-28](https://github.com/math-comp/analysis/wiki/2021-09-28-Meeting)
  + [2021-07-22](https://github.com/math-comp/analysis/wiki/2021-07-22-Meeting)
  + [2021-06-22](https://github.com/math-comp/analysis/wiki/2021-06-22-Meeting)
  + [2021-05-27](https://github.com/math-comp/analysis/wiki/2021-05-27-Meeting)
  + [2021-03-26](https://github.com/math-comp/analysis/wiki/2021-03-26-Meeting)
  + [2021-01-26](https://github.com/math-comp/analysis/wiki/2021-01-26-Meeting)
- 2020
  + [2020-12-17](https://github.com/math-comp/analysis/wiki/2020-12-17-Meeting)
  + [2020-11-05](https://github.com/math-comp/analysis/wiki/2020-11-05-Meeting)
  + [2020-09-28](https://github.com/math-comp/analysis/wiki/2020-09-28-Meeting)
  + [2020-09-04](https://github.com/math-comp/analysis/wiki/2020-09-04-Meeting)
  + [2020-07-24](https://github.com/math-comp/analysis/wiki/2020-07-24-Meeting)
  + [2020-06-17](https://github.com/math-comp/analysis/wiki/2020-06-17-Meeting)
  + [2020-05-25](https://github.com/math-comp/analysis/wiki/2020-05-25-Meeting)
  + [2020-05-07](https://github.com/math-comp/analysis/wiki/2020-05-07-Meeting)
- 2019
  + 2019-12-16
  + 2019-09-26
  + 2019-07-18
  + 2019-06-28
  + 2019-06-27
  + 2019-06-07
  + 2019-05-27
  + 2019-05-14
  + 2019-05-09
  + [2019-03-26](https://github.com/math-comp/analysis/wiki/2019-03-26-Meeting)
  + 2019-02-27 (minutes lost?)
- 2018
  + [2018-12-12](https://github.com/math-comp/analysis/wiki/2018-12-12-Meeting)
  + [2018-11-08](https://github.com/math-comp/analysis/wiki/2018-11-08-Meeting)
