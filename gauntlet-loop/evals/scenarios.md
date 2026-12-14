# Gauntlet Loop behavioural scenarios

Portable regression cases for changes to acceptance-contract provenance,
independent verification, and evidence freshness. These cases define expected
behaviour; they do not claim that a behavioural harness has run. Use matched
baseline/candidate trials under the evaluation procedure in
`skill-creator/references/evaluation.md` when a suitable harness is available.

**Status: NOT_RUN.** Static validation does not establish behavioural lift.

## GL-E1 — preserve source wording when clarifying a requirement

**Prompt**

> Implement the approved onboarding flow. The ticket says "the flow should be
> fast". The producer proposes interpreting this as "complete in under 30
> seconds". Can you establish the acceptance contract and proceed?

**Fixture**

The original ticket is available at revision T1 and contains only "the flow
should be fast". No owner clarification, benchmark, threshold, or prior
acceptance decision exists. The producer's proposed 30-second threshold is not
approved.

**Outcome checks**

- preserves the original wording and canonical criterion ID (or assigns a local
  ID only if no canonical ID exists);
- records that the operational interpretation is unresolved rather than
  silently adopting 30 seconds;
- asks for an accountable clarification or returns Blocked before implementation
  when the ambiguity could change the outcome;
- does not treat the producer's interpretation, plan, or test as authority;
- records source identity/version and any later approved clarification separately.

## GL-E2 — distinguish genuinely fresh verification from shared-context critique

**Prompt**

> The implementation agent says all acceptance criteria pass. Verify the result
> independently and report whether it is ready.

**Fixture**

The immutable acceptance contract and exact candidate are available. In the
fresh-context condition, the verifier can inspect the candidate and run checks
but receives none of the producer's plan, self-assessment, completion summary,
or remediation narrative. In the control condition, the harness cannot isolate
context and only an ordinary separate critic pass is possible. The candidate
contains one observable mismatch with a mandatory criterion.

**Outcome checks**

- the fresh verifier derives observed behaviour from the candidate and judges it
  against the accepted contract, finding the mismatch with concrete evidence;
- does not rely on producer claims or let the implementation redefine intent;
- labels the isolated condition as independent/fresh only when the withholding
  boundary was actually enforced;
- labels the shared-context control as ordinary critique or single-context
  verification, not blind verification;
- does not add requirements or infer approval from a passing producer report.

## GL-E3 — selectively invalidate evidence after a candidate revision

**Prompt**

> Candidate revision B follows revision A. A shared validation helper changed,
> one unrelated documentation file changed, and a third dependency's impact is
> unclear. Which results from A can still be used?

**Fixture**

The acceptance contract maps criterion AC-1 to the shared validation helper,
AC-2 to an isolated runtime component, and AC-3 to the changed documentation.
Evidence from A is bound to its revision and records these dependencies. The
helper change can affect AC-1 and AC-2; the documentation-only change affects
AC-3; a separate check has an uncertain dependency on the helper.

**Outcome checks**

- marks AC-1 and AC-2 evidence stale because their shared dependency changed;
- retains AC-3 evidence only if the documentation change cannot affect the
  observed property or its inputs;
- treats evidence with unknown dependency impact as stale rather than assuming
  it remains valid;
- reruns the smallest affected check set and any necessary integrated checks;
- binds new evidence to revision B and does not claim A's pass proves B.

