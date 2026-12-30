# ESTIMATES, NOT RESULTS: planning forecasts for blocked experiments

**Nothing in this file, including its figure, has been measured.** It is a planning aid kept apart
from [`paper_draft.md`](paper_draft.md), which reports measured results. Do not cite or quote these
numbers as findings. Measured numbers are in [`RESULTS.md`](../RESULTS.md).

> **Forecasts only.** The ranges and hypotheses below are the estimates already supplied
> in this draft. They are not measurements, confidence intervals, acceptance criteria
> or predictions from a fitted model. Numbers mentioned as evidence are labelled as
> observed. When a comparable scored run exists, add its observed value and provenance
> to [`paper_draft.md`](paper_draft.md) §4.1 and retire the matching forecast. Do not substitute results from a different
> substrate, regime or scorer.

The demo-sprint forecasts for seeds 1337 and 2024 have been retired: those rows are now
measured in `paper_draft.md` §4.1.

**Forecasts for blocked experiments.**

![Figure 1. Estimated ZHR only: full-regime A1/B7 reruns 0.97–0.99; Bronze plus Silver S1 0.93–0.99; Silver-trained S2 below 0.10; facts-conditioned Elliptic2 0.90–0.99.](paper_pending_zhr_estimates.svg)

**Figure 1.** These scenarios change seed, training data or substrate; the shared ZHR
scale does not make them head-to-head comparisons. Their blockers and rationale are below.

| Quantity | Status / blocker | Forecast only | Basis and limit |
|---|---|---|---|
| Full-regime A1 seed 1337 and B7 seed 2024, if rerun | Failed overfit checks | ZHR: Fig. 1; A1 Gate 8 indistinguishable | Other full-regime seeds anchor the ZHR estimate; the sprint regime was indistinguishable at all three seeds (`paper_draft.md` §4.1). B7 does not enter Gate 8. |
| S2 (graph only) after Silver training | Silver not built | ZHR: Fig. 1 | Observed H1 of 1.000 at all Bronze-trained seeds. Whether Silver changes recoverability is untested. |
| S1 trained on Bronze + Silver | Silver not built | ZHR: Fig. 1; H9 below observed Bronze test baseline 0.903 only if outputs include more exculpatory context | Greater surface variety could affect both claim extraction and genuine faithfulness. |
| Elliptic2 facts-conditioned generator | Access not requested | ZHR: Fig. 1; coverage below AMLworld's | Fewer available facts change opportunities for H2/H3 and the required-fact denominator. Neither forecast is established across substrates. |
| Silver discard rate with registered teachers | No credentials; spend not authorised | 0.40–0.80 | The substitute pilot's observed 0.94 discard mixes generation and verification effects; stronger teachers do not fix the verifier. |
| Method A/B claim-verdict κ with registered judge | Not run | 0.20–0.50 | Observed substitute κ was 0.079; stronger judging need not fix segmentation. |
| Human-study ordinal Krippendorff α | Ethics application not submitted | 0.50–0.70 | Planning assumption, not derived from project ratings. |
| Human-study system ranking | No recruited participants | Template and trained arms close on accuracy; trained arms preferred on readability; neither fixes H9 | Observed H9 parity motivates the omission hypothesis. No observed readability or accuracy ratings support the forecast. |
