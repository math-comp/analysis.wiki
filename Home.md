# Guides

- [FAQ](https://github.com/math-comp/analysis/wiki/FAQ)
- [Documentation](https://github.com/math-comp/analysis#documentation) (link inside the README)
  + [What's where?](https://github.com/math-comp/analysis/wiki/What's-where%3F)

- [How to contribute](https://github.com/math-comp/analysis/blob/master/CONTRIBUTING.md)
- [How to document](https://github.com/math-comp/math-comp/wiki/How-to-document) (link to the MathComp wiki)

- [How to release](https://github.com/math-comp/analysis/wiki/HOWTORELEASE)
- [How to bump](https://github.com/math-comp/analysis/wiki/How-to-bump)

# Meetings

## Next meeting

Date: 2024-02-09 at 14:00-15:00 (Paris Time)
- poll: https://framadate.org/XMI2ZG5hAIoNdhjD
- video: https://jitsi.riot.im/mathcomp_analysis

## Topics for the next meeting (please edit)

- Check TODOs from the last meeting (https://github.com/math-comp/analysis/wiki/2023-12-21-Meeting)

- Announcements:
  + Mathcomp-Analysis 0.7.0 has been released
    * BTW, any clue about [issue #1169](https://github.com/math-comp/analysis/issues/1169) ?
  + MathComp-Analysis 1.0.0 has been released
  + feedback is welcome
    * about the https://github.com/math-comp/analysis/blob/master/README.md

- issue triaging:
  + about exports and `contra.v` [issue #1157](https://github.com/math-comp/analysis/issues/1157)
  + about the infamous monotonous [issue #1133](https://github.com/math-comp/analysis/issues/1133)
  + progress on [issue #1126](https://github.com/math-comp/analysis/issues/1126) ?
  + time to address the simplification of the filter layer from the long-standing issues?

- PR triaging:
  + splitting `topology.v` [PR #1166](https://github.com/math-comp/analysis/pull/1166)
    * does it call for version 1.1.0
  + `mulr_rev` [PR #1122](https://github.com/math-comp/analysis/pull/1122)
    * already discussed during the last meeting
    * failed to figure out how to take advantage of `R^C` from MathComp
  + report on [issue #965](https://github.com/math-comp/analysis/issues/965)
    * recently merged: total_variation [PR #1118](https://github.com/math-comp/analysis/pull/1118)
    * to be merged: LDT [PR #1065](https://github.com/math-comp/analysis/pull/1065)
      - if would help if somebody can check
      - `locally_integrable`, `integrable` w.r.t. `setT`?!

- Questions from issues:
  + `sigma_finiteP` [issue #1080](https://github.com/math-comp/analysis/issues/1080)
  + `expRMm` [issue #1094](https://github.com/math-comp/analysis/issues/1094)
  + about `patch` [issue #1100](https://github.com/math-comp/analysis/issues/1100)
  + `+` vs. `\+` [issue #1077](https://github.com/math-comp/analysis/issues/1077)

### Long-standing issues

- Documentation:
  + how to prove that something is a `nbhs`?
    * NB: already partially addressed in [FAQ](https://github.com/math-comp/analysis/wiki/FAQ)
    * impacted by the port to Hierarchy-builder [#915](https://github.com/math-comp/analysis/pull/915)
- Simplification of the filter layer
  + see [#300](https://github.com/math-comp/analysis/pull/300) and [#282](https://github.com/math-comp/analysis/pull/282)
  + impacted by the port to Hierarchy-builder [#915](https://github.com/math-comp/analysis/pull/915)
- Issue related to Landau:
   + typechecking in Landau notations using `derive.v`

## Summary of the last meetings

- [2023-12-21 Meeting](https://github.com/math-comp/analysis/wiki/2023-12-21-Meeting)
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
