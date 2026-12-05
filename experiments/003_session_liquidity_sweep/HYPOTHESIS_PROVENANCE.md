# Hypothesis Provenance — Experiment 003

**Document type:** Retrospective provenance audit  
**Audit note created:** 2026-12-05  
**Experiment:** Session Liquidity Sweep with Structural Confirmation  
**Market:** XAU/USD, M15, UTC  
**Status:** Hypothesis provenance partially documented; independence not established

## Purpose

This note records what the currently reviewed local research artifacts and Git history support about the origin and timing of Experiment 003. It does not reconstruct undocumented motives or claim that the hypothesis was selected independently when the available evidence cannot establish that.

## Verified chronology

- Experiment 001 pre-registration is dated 2026-09-13. Its final verdict was committed on 2026-09-14.
- Experiment 002 pre-registration was committed on 2026-09-14. Its final verdict was committed on 2026-09-15.
- Git history records commit `51a630a`, dated 2026-09-17 00:54:08 +0330, with message: `exp003: preregister session liquidity sweep`.
- The reviewed Experiment 003 pre-registration defines an XAU/USD London-session sweep of the Asian range, followed by objective FVG structural confirmation, and specifies a paired random-direction benchmark and bootstrap-based decision rule.
- The reviewed My Second Brain recovery notes describe Experiment 003 as pre-registered/designed but blocked by reliable data access. The reviewed artifacts do not contain a completed empirical verdict.

## What this evidence does and does not establish

The chronology establishes that Experiment 003 was registered after the verdicts for Experiments 001 and 002. It does **not** establish whether those earlier results influenced the choice of the Experiment 003 hypothesis.

In the artifacts reviewed for this note, no contemporaneous, dated hypothesis-origin record was found that explicitly states:
- what first motivated the session-liquidity hypothesis;
- whether the results or lessons from Experiments 001 and 002 influenced its selection;
- which alternative hypotheses were considered or discarded before registration.

Therefore, the independence of hypothesis generation is **unknown**, not proven and not disproven. This is a documentation gap, not evidence of misconduct.

## Separation of learning and confirmation

Learning from previous experiments to improve research infrastructure, causal validation, auditability, or reporting is distinct from selecting a new market hypothesis in response to prior outcomes. Both can occur in an iterative research program, but any influence of earlier results on hypothesis selection should be disclosed rather than described as full independence.

Experiment 003's frozen specification and evaluation rules help constrain post-registration changes. They do not, by themselves, prove that the hypothesis was generated independently of prior experiments.

## Prospective rule

For future experiments, record before accessing evaluation results:
1. the date and source of the initial idea;
2. prior experiments or observations that influenced the hypothesis;
3. alternatives considered and the rationale for choosing this one;
4. what is exploratory versus confirmatory;
5. the frozen data, benchmark, costs, metrics, and decision thresholds;
6. which data are reserved for untouched confirmation.

Do not backdate this note or fill historical gaps with guesses. If the original motivation is remembered but was not documented contemporaneously, record it separately as a retrospective recollection, clearly labeled as such.

## Audit conclusion

**Conclusion:** Experiment 003 was preregistered after Experiments 001 and 002 had produced verdicts. The available records do not establish whether those verdicts affected hypothesis selection. Public claims should acknowledge this limitation. This note is a retrospective audit record created on 2026-12-05, not a contemporaneous preregistration amendment.

## Retrospective recollection of the original idea

**Recorded:** 2026-12-05  
**Source:** Researcher's retrospective recollection; not a contemporaneous note.

The researcher recalls that the original motivation came from a broader idea: investigate whether trading sessions have a measurable effect on trading and market behavior. Experiment 003's session-liquidity hypothesis arose in the context of exploring session-related effects.

The local notes reviewed include a separate project, P004 — BTC Intraday Session Effects, documented in recovery snapshots dated 2026-09-20 and 2026-09-21. Those records show that session effects were studied as a broader research topic, but they post-date Experiment 003's recorded registration commit on 2026-09-17. They therefore do not independently verify that the broader idea was documented before Experiment 003 was selected.

The available evidence still does not establish precisely when the specific XAU/USD sweep-and-FVG hypothesis was first formulated, or whether the verdicts from Experiments 001 and 002 influenced its selection. The recollection supports the broader motivation as reported by the researcher; it does not prove that hypothesis selection was independent of prior results.

This section is retrospective and must not be represented as part of the original pre-registration or as a contemporaneous record.
