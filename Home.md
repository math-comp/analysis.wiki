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

Date: 2024-10-10 (Thu.) 14:00--15:00 (Paris Time)
- poll: https://framadate.org/z74878uodlbotQjW
- visio: https://jitsi.riot.im/mathcomp_analysis

### Topics (please edit) :writing_hand:

- Check TODOs from the last meeting (https://github.com/math-comp/analysis/wiki/2026-06-26-Meeting)

- about the splitting of `topology.v` ([issue 1167](https://github.com/math-comp/analysis/issues/1167))
  + Zachary's plan is almost complete
  + already merged:
    * https://github.com/math-comp/analysis/pull/1166
    * https://github.com/math-comp/analysis/pull/1324
    * https://github.com/math-comp/analysis/pull/1338
  + related pending [issue 1067](https://github.com/math-comp/analysis/issues/1067) (`real_topology.v`) (was proposed by Saikawa)

- splitting of `normedmodule.v`
  + [issue 1339](https://github.com/math-comp/analysis/issues/1339)
  + [on zulip also](https://coq.zulipchat.com/#narrow/stream/237666-math-comp-analysis/topic/Rearranging.20normedtype.2Ev)
  + NB(rei): I would advocate for an incremental split that spans at least one release like we did for `topology.v` because there was unexpected (minor) problems (with the CI) and because the reviews proved useful to fix and improve the doc (and also for the changelog)

- splitting `lebesgue_measurable.v`
  + [issue 1315](https://github.com/math-comp/analysis/issues/1315)
  + the Lebesgue measure appears in the middle of the file, the first half is rather about measurable functions over the real numbers or the extended real numbers

- create issues for the following topics?
  + changing the convention in `convex.v` to fit Infotheo (https://github.com/math-comp/analysis/wiki/2026-06-26-Meeting)
     * the sooner the better
     * related to [issue 860](https://github.com/math-comp/analysis/issues/860)
  + `coq-mathcomp-real package` (https://github.com/math-comp/analysis/wiki/2026-06-26-Meeting)
     * it might be good to have a version of the `packager` of MathComp for MathComp-Analysis

- PR triaging:
  + [PR 1340](https://github.com/math-comp/analysis/pull/1340) on continuous functions
  + [PR 1300](https://github.com/math-comp/analysis/pull/1300) on topological vector spaces
    * should it be reviewed and merged as is (just the addition of a structure) or should we wait for more theorems to be included ?
  + [PR 912](https://github.com/math-comp/analysis/pull/912) on probabilistic programming languages
    * this PR relies on `lra` and the CI fails because of that, what can we do?
      (very soon we will start using `lra` in `master` probably

- issue triaging:
  + naming issues:
    * [issue 1269](https://github.com/math-comp/analysis/issues/1269) (naming of `set_mem`))
    * [issue 1292](https://github.com/math-comp/analysis/issues/1292) (about the `opp` prefix/suffix)
  + questions:
    * shall we close [issue 759](https://github.com/math-comp/analysis/issues/759) now that relations have found a place in `classical_sets.v`?
    * [issue 1268](https://github.com/math-comp/analysis/issues/1268) (about `at_point` and `principal_filter`)
    * [issue 1077](https://github.com/math-comp/analysis/issues/1077) (about `measure_addE`)
  + [issue 271](https://github.com/math-comp/analysis/issues/271) (about landau and Banach-Steinhaus)
  + [issue 1320](https://github.com/math-comp/analysis/issues/1320) (near message error)

- PRs for which reviews have more or less started (feel free to jump in):
  + [PR 1256](https://github.com/math-comp/analysis/pull/1256) on the `{mfun _ >-> _}` type for measurable functions
  + [PR 1331](https://github.com/math-comp/analysis/pull/1331) on completely regular spaces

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
  + [2014-10-10](https://github.com/math-comp/analysis/wiki/2024-10-10-Meeting)
  + [2024-06-26](https://github.com/math-comp/analysis/wiki/2024-06-26-Meeting)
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
