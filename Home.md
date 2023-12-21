# Guides

- [FAQ](https://github.com/math-comp/analysis/wiki/FAQ)
- [How to release](https://github.com/math-comp/analysis/wiki/HOWTORELEASE)
- [How to document](https://github.com/math-comp/math-comp/wiki/How-to-document) (link to the MathComp wiki)
- [How to bump](https://github.com/math-comp/analysis/wiki/How-to-bump)
- [Documentation](https://github.com/math-comp/analysis#documentation) (link inside the README)
  + [What's where?](https://github.com/math-comp/analysis/wiki/What's-where%3F)

# :new: Compatibility of MathComp-Analysis with MathComp 2

We plan to release a version of MathComp-Analysis compatible with MathComp 2 by January 2024.

This version is in preparation as the branch `hierarchy-builder`.

To maintain this branch up-to-date, PR targeting master should systematically be (forward)ported to the `hierarchy-builder` branch (use `cherry-pick`, **not** rebase **nor** merge).
Any PR that is merged in the master branch should be tagged with the `TODO: HB port` label until an issue is open or a PR is submitted.
Cf https://github.com/math-comp/analysis/issues?q=label%3A%22TODO%3A+HB+port%22 for the list of PR that have to be ported.

Until a proper release, it is possible to use the current version of MathComp-Analysis compatible with MathComp 2 by doing the following:
1. Clone the github repository of MathComp-Analysis
2. checkout the `hierarchy-builder` branch
3. `opam install ./coq-mathcomp-classical.opam`
   and then `opam install ./coq-mathcomp-analysis.opam`

This can be useful to port to MathComp 2 projects that depend on MathComp-Analysis.

# Meetings

## Next meeting

Date: 2023-12-21 at 14:00-15:00 (Paris Time)
- video : https://jitsi.riot.im/mathcomp_analysis

## Topics for the next meeting (please edit)

- Check TODOs from the last meeting (https://github.com/math-comp/analysis/wiki/2023-10-16-Meeting)
- which keywords to add to opam files?
- release of MathComp-Analysis 1.0.0
  + the documentation needs to be updated following in the `hiearchy-builder` branch
  + in particular `topology.v`
  + or shall we release 1.0.0 without the doc updated?
- release of MathComp-Analysis 0.6.7 before Christmas 
- PR #1119 (adding a `contraposition` tactic)
- making classical a standalone library
- Zorn's variation:
  + PR by Saikawa-san: https://github.com/math-comp/analysis/pull/1117
- documentation using coq2html:
  + here is a PR that does minimal changes https://github.com/math-comp/analysis/pull/1108
  + the result can be seen: https://yoshihiro503.github.io/coq2html/
  + still a few bugs but it does not use sed and allows for markdown
  + drop coqdoc for the next release?
  + issue related to documentation: https://github.com/math-comp/analysis/issues/1071
- PR triaging:
  + https://github.com/math-comp/analysis/pull/1029 (adapting) -> Pierre?
  + https://github.com/math-comp/analysis/pull/1121 (lim sup)
  + https://github.com/math-comp/analysis/pull/1083 (radon nikodym chain rule)
    * looking for a reviewer?
  + https://github.com/math-comp/analysis/pull/1122 (easy fix but that raises the question of the status of `forms.v`)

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

- [2023-10-16 Meeting](https://github.com/math-comp/analysis/wiki/2023-10-16-Meeting)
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
