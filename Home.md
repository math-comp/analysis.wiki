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

Date: TBD 2023-10-16 (Mon) 14:00-15:00 (Paris Time)
- poll: https://framadate.org/i2ddukac7GEGkgYE
- video : https://jitsi.riot.im/mathcomp_analysis

## Topics for the next meeting (please edit)

- Check TODOs from the last meeting (https://github.com/math-comp/analysis/wiki/2023-07-27-Meeting)
- merge the [Idioms section of CONTRIBUTING.md](https://github.com/math-comp/analysis/blob/master/CONTRIBUTING.md#idioms) and the Wiki [FAQ](https://github.com/math-comp/analysis/wiki/FAQ) ?
- PR triaging:
  + PRs used to prove [Chernoff's bound](https://github.com/math-comp/analysis/pull/1053)
    * [PR 1061](https://github.com/math-comp/analysis/pull/1061) (the composition of `mfun`'s is an `mfun`)
    * [PR 1060](https://github.com/math-comp/analysis/pull/1060) (properties of `normr` that couldn't be found)
  + [PR 1047](https://github.com/math-comp/analysis/pull/1047) (generalization of `expR` to extended real numbers)
  + [PR 1000](https://github.com/math-comp/analysis/pull/1000) (Minkowski's inequality)
- undraft https://github.com/math-comp/analysis/pull/1041 ?
  + does it supersede https://github.com/math-comp/analysis/pull/1040 ?
- [MathComp-Analysis 1.0](https://github.com/math-comp/analysis/milestone/29) (for MathComp 2) to be released in January 2024?
  + although a [MathComp 2 branch](https://github.com/math-comp/analysis/pull/951) is kept up-to-date,
    it has a number of "competing inheritance path" warnings...
  + NB: [MathComp-Analysis 0.6.6](https://github.com/math-comp/analysis/milestone/28) also planned
- follow-up from the last meeting:
  + balls in Vitali's lemmas:
    * tentative definition: https://github.com/affeldt-aist/analysis/blob/vitali_lemma/theories/normedtype.v#L6162-L6177
    * new statement: https://github.com/affeldt-aist/analysis/blob/vitali_lemma/theories/normedtype.v#L6311-L6321
- issue triaging:
  + renamings:
    * https://github.com/math-comp/analysis/issues/1051
    * https://github.com/math-comp/analysis/issues/1052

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

- [2023-07-27 Meeting](https://github.com/math-comp/analysis/wiki/2023-07-27-Meeting)
- [2023-06-21 Meeting](https://github.com/math-comp/analysis/wiki/2023-06-21-Meeting)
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
