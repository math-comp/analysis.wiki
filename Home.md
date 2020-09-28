# Guides

## How to release

[How to release](https://github.com/math-comp/analysis/wiki/HOWTORELEASE)

## FAQ

[FAQ](https://github.com/math-comp/analysis/wiki/FAQ)

# Meetings

## Next meeting

Date: 2020-09-28 Mon 11:00-12:00 (Paris time)

Topics (please edit):
- Priority topics:
  + TODOs from the last meeting (https://github.com/math-comp/analysis/wiki/2020-09-04-Meeting)
  + how to deal with issue https://github.com/math-comp/analysis/issues/255 about redundancies between realseq and sequences
  + collect comments about issue https://github.com/math-comp/analysis/issues/261 ("move contents out of `normedtype.v`")
  + Merging of eudoxus reals (https://github.com/math-comp/analysis/pull/116)?
  + Does the CI handle hb (e.g., https://github.com/math-comp/analysis/pull/224)?
  + Progress report about integral_sketch (see below)
  + Merging easy PRs
- Recurring topics:
  + Issues related to Landau:
    * typechecking in Landau notations using `derive.v`
    * https://github.com/math-comp/analysis/issues/103 (about Landau notations)
      - (partially addressed by already-merged PR https://github.com/math-comp/analysis/pull/216)
    * https://github.com/math-comp/analysis/issues/2 (about Landau)
  + enrich "How to contribute" guide:
    * https://github.com/math-comp/analysis/pull/197
  + branches maintenance (find and delete dead branches, etc.)
  + experience report about nix
  + documentation: how to prove that something is a `nbhs`
  + what are the participants working on or willing to work on?

Progress report about integral_sketch:
- started with the file `integral.v` written by the meeting participants some time ago
  + just a sketch, in particular no proofs
  + `measurableType` not available, theory of extended real numbers under-developed
- since then, we have merged into master:
  + a theory of sequences of real numbers (`sequences.v`)
  + the pseudometric structure of extended real numbers
  + a small theory of sequences of extended real numbers
  + the basics of `measurableType` (with the proof of the Boole inequality (`measure.v`))
- during this summer, we have:
  + further developed the theory of sequences of extended real numbers (PR 264)
  + developed a small theory of countable sums
    * http://fourier.math.uoc.gr/~mathweb/lnotes/papadimitrakis+graduate-measure-theory.pdf 
    * definition 1.4 page 23
    * proposition 2.3 page 23
    * proposition 2.6 page 26
    * based on a small theory of countable sets (`cardinality.v`)
  + `measure.v` now features
    * a small hierarchy using hierearchy-builder (`SemiRingOfSets`, `RingOfSets`, `Measurable`)
    * definitions of "negligibe" and outer measure
  + `measure_wip.v` contains two proofs of interest for measure theory
    * https://lefevre.perso.math.cnrs.fr/PagesPerso/enseignement/Archives/Lebesgue.pdf
    * theorem 5 page 3 (Caratheodory's theorem)
    * proposition 11 (construction of an outer measure from a measure)

## Summary of the last meetings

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
