# Guides

- [FAQ](https://github.com/math-comp/analysis/wiki/FAQ)
- [How to release](https://github.com/math-comp/analysis/wiki/HOWTORELEASE)
- [How to document](https://github.com/math-comp/analysis/wiki/How-to-document)
- [How to bump](https://github.com/math-comp/analysis/wiki/How-to-bump)
- [Documentation](https://github.com/math-comp/analysis#documentation) (link inside the README)

# Port to Hierarchy Builder

PR targeting master should systematically be (forward)ported to the `hierarchy-builder` branch (use `cherry-pick`, **not** rebase **nor** merge).
Any PR that is merged in the master branch should be tagged with the `TODO: HB port` label until an issue is open or a PR is submitted.
Cf https://github.com/math-comp/analysis/issues?q=label%3A%22TODO%3A+HB+port" for the list of PR that have to be ported.

# Meetings

## Next meeting

Date: 2023-04-20 at 14:00-15:00 (Paris Time)
- video : https://jitsi.riot.im/mathcomp_analysis

## Topics for the next meeting (please edit)

- Check TODOs from the last meeting (https://github.com/math-comp/analysis/wiki/2023-02-06-Meeting)
- follow-up of the conversation about `probability.v` [PR 516](https://github.com/math-comp/analysis/pull/516):
  + should we put counter-examples in a Module, in a special file, have a naming scheme for them?
- discussion about the scope discipline and order displays, particularly with extended reals
  (c.f., the discussion in [math-comp/980](https://github.com/math-comp/math-comp/pull/980))
- public announcement: regarding compatibility, from now on we should
  + target PRs on master when possible and, once merged, cherry-pick on hierarchy-builder
  + target other PRs on hierarchy-builder
- Modules vs Factories. I can't tell whether we generally want to encode properties into HB mixins or Modules. Things like "Hausdorff", "continuous", "convex", that refine structures rather than add new ones, in particular. For an example of a module, see the countable uniformity stuff. Could this be a factory? I would love to have some guidance on this.  See https://github.com/math-comp/analysis/pull/885 for an example.
- close the following PRs?:
  + https://github.com/math-comp/analysis/pull/345
  + https://github.com/math-comp/analysis/pull/346
- merge https://github.com/math-comp/analysis/pull/833 after all?
- question about type classes and canonical structures https://github.com/math-comp/analysis/issues/901
- check the milestone https://github.com/math-comp/analysis/milestone/24 so that we can release 0.6.2
- the PR on convexity has been merged
  + conversation partly recorded as issue https://github.com/math-comp/analysis/issues/904
- usage report about `itv.v`: https://github.com/math-comp/analysis/pull/895/commits/6651de18b9d5bc978d6f28c9c00d0b4ae612d049

## Long-standing issues

- Documentation:
  + Enrich the "How to contribute" guide (https://github.com/math-comp/analysis/blob/master/CONTRIBUTING.md)
  + how to prove that something is a `nbhs`?
    * NB: already partially addressed in [FAQ](https://github.com/math-comp/analysis/wiki/FAQ)
    * impacted by the on-going port to Hierarchy-builder
- The merge of sequences and sums over general sets (see `esum.v` and `realsum.v`)
- Simplification of the filter layer
  + see [#300](https://github.com/math-comp/analysis/pull/300) and [#282](https://github.com/math-comp/analysis/pull/282)
  + impacted by the on-going port to Hierarchy-builder
- Issues related to Landau:
   + typechecking in Landau notations using `derive.v`
    * issue [#103](https://github.com/math-comp/analysis/issues/103) (Rework landau's documentation and naming convention)
      - (partially addressed by already-merged PR [#216](https://github.com/math-comp/analysis/pull/216))
    * Issue [#2](https://github.com/math-comp/analysis/issues/2) (Fix 'the_* landau notation to improve readability)

## Summary of the last meetings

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
