# Guides

- [FAQ](https://github.com/math-comp/analysis/wiki/FAQ)
- [How to release](https://github.com/math-comp/analysis/wiki/HOWTORELEASE)
- [How to document](https://github.com/math-comp/analysis/wiki/How-to-document)
- [Documentation](https://github.com/math-comp/analysis#documentation) (link inside the README)

# Meetings

## Next meeting

Date: 2022-04-12 at 14:00-15:00 (Paris Time)
- [mathcomp_analysis jitsi](https://jitsi.riot.im/mathcomp_analysis)

## Topics for the next meeting (please edit)

- News: we have released [0.5](https://github.com/math-comp/analysis/releases/tag/0.5.0) 20 days ago
  + doc updated as https://math-comp.github.io/analysis/htmldoc_0_5_0/index.html but does not display in the browser,
    any idea why?
- classic/analysis split OPAM packages ([#600](https://github.com/math-comp/analysis/pull/600))
- notation `oo`/`infty` ([#597](https://github.com/math-comp/analysis/issues/597))
  + this has been closed by [#615](https://github.com/math-comp/analysis/pull/615)
- external contributors can't use the `wish` tag? (see [#607](https://github.com/math-comp/analysis/issues/607))
- new notation scheme for integrals, closer to mathcomp's ASCII
  + related minor PR: [#634](https://github.com/math-comp/analysis/pull/634)
- is the use of `esumB` in [#628](https://github.com/math-comp/analysis/pull/628/) (equivalence between series and integral over the counting measure) ok?
  + based on [#598](https://github.com/math-comp/analysis/pull/598) (counting measure)
  + assumes
    * [#614](https://github.com/math-comp/analysis/pull/614) (improvements of `sequences.v`)
    * [#616](https://github.com/math-comp/analysis/pull/616) (dirac measure)
    * [#620](https://github.com/math-comp/analysis/pull/620) (sum of measures)
- PR to merge?:
  + [#541](https://github.com/math-comp/analysis/pull/541) (displays for measures)
  + [#624](https://github.com/math-comp/analysis/pull/624) (renaming of `funennp`)
  + [#574](https://github.com/math-comp/analysis/pull/574) (countable additivity of integral for nng functions)
    * [#632](https://github.com/math-comp/analysis/pull/632) (countable additivity for integrable functions)
  + [#545](https://github.com/math-comp/analysis/pull/545) (Arzela main lemmas)
- progress on LRA [math-comp/algebra-tactics#54](https://github.com/math-comp/algebra-tactics/pull/54) (time permitting)
- consider merging [#489](https://github.com/math-comp/analysis/pull/489) (expressed sup with supremums)?
- stalled PR:
  + [#487](https://github.com/math-comp/analysis/pull/487) (change inequality in ereal_{d,}nbhs and {p,n}infty_{d,}nbhs)
- theory of cantor sets (https://github.com/math-comp/analysis/pull/627)
- Check TODOs from the last meeting (https://github.com/math-comp/analysis/wiki/2022-02-24-Meeting)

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
