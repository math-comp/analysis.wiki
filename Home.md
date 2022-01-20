# Guides

- [FAQ](https://github.com/math-comp/analysis/wiki/FAQ)
- [How to release](https://github.com/math-comp/analysis/wiki/HOWTORELEASE)
- [Documentation](https://github.com/math-comp/analysis#documentation) (link inside the README)

# Meetings

## Next meeting

Date: January, 20 (Thu) at 14:00-15:00 (Paris Time)
- jitsi: https://jitsi.riot.im/mathcomp_analysis

## Topics for the next meeting (please edit)

- Check TODOs from the last meeting (https://github.com/math-comp/analysis/wiki/2021-12-16-Meeting)
- Announcements:
  + from now, use `Unshelve` instead of `Grab`
  + support for Coq 8.11 and 8.12 dropped, support for Coq 8.15 added
- about documentation
  + we tentatively generated html document with math-comp tools (https://math-comp.github.io/analysis/htmldoc_0_3_12/)
  + as a first step towards cleaning, address old comments:
    * [issue 503](https://github.com/math-comp/analysis/issues/503)
    * ~~[issue 515](https://github.com/math-comp/analysis/issues/515)~~
    * [issue 521](https://github.com/math-comp/analysis/issues/521)
    * [issue 522](https://github.com/math-comp/analysis/issues/522)
    * [issue 523](https://github.com/math-comp/analysis/issues/523)
    * [PR 524](https://github.com/math-comp/analysis/pull/524)
  + file to better document? 
    * boolp ([issue 507](https://github.com/math-comp/analysis/issues/507))
  + [Wiki entry](https://github.com/math-comp/analysis/wiki/How-to-document) about documentation format
  + Later we can try out [alectryon](https://github.com/cpitclaudel/alectryon)
    (see [PR 458](https://github.com/math-comp/analysis/pull/458))
- PRs in progress:
  + [PR 505](https://github.com/math-comp/analysis/pull/505) (fix boundary conditions) ([issue 408](https://github.com/math-comp/analysis/issues/408))
  + improvements:
    * [PR 511](https://github.com/math-comp/analysis/pull/511) (posnum)
    * [PR 492](https://github.com/math-comp/analysis/pull/492) (functions and cardinality)
  + [PR 487](https://github.com/math-comp/analysis/pull/487) (replacing strict inequalities)
- PRs to merge:
  + merge [PR 474](https://github.com/math-comp/analysis/pull/474)? (Hausdorff product)
  + about `ereal.v`:
    * merge [PR 514](https://github.com/math-comp/analysis/pull/514)?
    * merge [508](https://github.com/math-comp/analysis/pull/508)?
  + merge [PR 517](https://github.com/math-comp/analysis/pull/517)? (unicode symbols for company-coq)
  + merge [PR 489](https://github.com/math-comp/analysis/pull/489)? (sup with supremums)
    * though the cleaning of the theory of sup/inf and ereal_sup/ereal_inf is not completed,
      can we merge and issue to reboot later, since it is already an improvement?

## Recurring topics

- Documentation:
  + Enrich "How to contribute" guide (https://github.com/math-comp/analysis/blob/master/CONTRIBUTING.md)
  + TODO: how to prove that something is a `nbhs`? (produce an issue)
    * TODO: produce an issue (NB: already partially addressed in the [FAQ](https://github.com/math-comp/analysis/wiki/FAQ))
- Integration theory
  + See PRs [#371](https://github.com/math-comp/analysis/pull/371), [#378](https://github.com/math-comp/analysis/pull/378),
    [#404](https://github.com/math-comp/analysis/pull/404)
- The merge of sequences and sums over general sets
  + See csum.v and realsum.v
- Simplification of the filter layer
  + See PRs [#300](https://github.com/math-comp/analysis/pull/300), [#282](https://github.com/math-comp/analysis/pull/282)
- Issues related to Landau:
   + typechecking in Landau notations using `derive.v`
    * issue [#103](https://github.com/math-comp/analysis/issues/103) (Rework landau's documentation and naming convention)
      - (partially addressed by already-merged PR [#216](https://github.com/math-comp/analysis/pull/216))
    * Issue [#2](https://github.com/math-comp/analysis/issues/2) (Fix 'the_* landau notation to improve readability)

## Summary of the last meetings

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
