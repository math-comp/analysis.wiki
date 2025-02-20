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

Date: 2025-02-20 14:00--15:00 (Paris Time)
- poll: https://framadate.org/3i3y6l93FS7Fescb
- visio: https://rendez-vous.renater.fr/mathcomp_analysis

### Topics (please edit) :writing_hand:

- Check TODOs from the last meeting (https://github.com/math-comp/analysis/wiki/2024-10-10-Meeting)

- 1.9.0 is out and the opam package available in the pipeline!

- Towards Lp spaces
  + we need seminorms:
    * in MathComp master: https://github.com/math-comp/math-comp/commit/5b293e7fbe1593cefd54af9287a0e22c57b894a2
      - this should be enough to continue working on [Lp spaces](https://github.com/math-comp/analysis/pull/1230)
    * related MathComp PR: [Splitting ssrnum and adding ordered zmodules](https://github.com/math-comp/math-comp/pull/1338)
      - in this PR, `zmodext` contains the definition of `\bar R`
  + TODO? extract setoid stuff and `ess_sup` related lemmas from Lp spaces?
    * everything does not need to wait for the next MathComp release!

- Collecting ideas to split files:
  + Note that `lebesgue_measure.v` has been split recently
  + [`lebesgue_integral.v`](https://github.com/math-comp/analysis/issues/1369)
    * take out simple functions?
    * put `Rintegral` aside?
  + [`normedmodtype.v`](https://github.com/math-comp/analysis/issues/1339)
```
As far as I can see, I see five parts in this file, not well ordered:
    PseudoMetricNormedZmodules depending on numDomains
    PseudoMetricNormedZmod depending on numFieldType
    NormedModules depending on numDomains
    NormModules depending on numFieldTypes
    Theorems about realFied, in the last sections.
In particular, some lemmas about PseudoMetricNormedZmod depending on numFieldType (as add_continuous) are proved quite late, after the introduction of NormedModules.
I am not sure yet normedmodtype.v can be separated in 5 files, happy to discuss a better way to split it.
```

- issue triaging:
  + [about the `%E` notation scope](https://github.com/math-comp/analysis/issues/1476)
  + [about the naming of `eq_exists2`](https://github.com/math-comp/analysis/issues/1427)

- Observation:
  + Many `Warning: HB: no new instance is generated` are generated at compilation time

- questions:
  + about notations for derivation
    * [notation for derivation](https://github.com/math-comp/analysis/issues/1462)
    * [(old) issue 68](https://github.com/math-comp/analysis/issues/68)
  + [about interior notation](https://github.com/math-comp/analysis/issues/1458)
  + about naming:
    * [cvgeMl/cvgeMr](https://github.com/math-comp/analysis/issues/1463)
    * [oppr/oppl](https://github.com/math-comp/analysis/issues/1292), here is what we said in the previous meeting:
```
    nobody knows whether we should use opp or oppr
    relation with continuousN?
        this is for the use of opp individually, when composed with a function f, we use a prefix
        TODO: ask online
```
  + about mathematical structures
    * close [(old) issue 154](https://github.com/math-comp/analysis/issues/154) ?
    * what we said about this issue in 2021:
```
    probably not done, we addressed for arbitrary numFieldTypes, we might need to several instantiations for the real closure
    TODO: Marie to push cauchetoile.v
```

- PR triaging:
  + Upcoming consequences of [Potentially zero rings](https://github.com/math-comp/math-comp/pull/1319) on mathcomp analysis
  + short PR: [fiberwise](https://github.com/math-comp/analysis/pull/1382)
  + short PR: [adapt to mc#1256](https://github.com/math-comp/analysis/pull/1379)
  + put a milestone to https://github.com/math-comp/analysis/pull/337 ?
  + put a milestone to https://github.com/math-comp/analysis/pull/1399 ?
  + close [PR 1010](https://github.com/math-comp/analysis/pull/1010)?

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
  + [2024-10-10](https://github.com/math-comp/analysis/wiki/2024-10-10-Meeting)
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
