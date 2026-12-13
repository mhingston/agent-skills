# Agent specialisation and partial evaluation

Use this pattern when a reusable agent or workflow is repeatedly invoked with a
stable environment, policy, tool surface, or responsibility. The aim is to do
known work once, before execution, and leave only genuinely task-dependent work
for the runtime.

## Core idea

Partial evaluation takes a general program plus inputs known in advance and
produces a residual program specialised for the remaining inputs.

For agentic systems, the analogous transformation is:

- **Static inputs** — facts expected to remain fixed for a run or a bounded set
  of runs: repository identity and revision, workflow stage, role contract,
  approved tool set, policy version, output schema, environment capabilities,
  and stable project conventions.
- **Dynamic inputs** — facts that must be discovered or decided at execution
  time: the task, current diff, test results, newly encountered evidence,
  unresolved semantic judgements, and external state that may have changed.
- **Residual agent/workflow** — an explicit, inspectable configuration or
  executable that binds the static inputs and accepts the dynamic inputs.

This is an architectural analogy, not necessarily formal, semantics-preserving
partial evaluation of a programming language. Prompt reduction or precomputed
context is semantic specialisation; model fine-tuning or weight adaptation is a
different mechanism and should not be labelled partial evaluation without
qualification.

## Where to specialise

Look for repeated work that currently happens inside every agent invocation:

- resolving the repository, workspace, language, build/test commands, and
  project conventions;
- selecting the workflow stage, responsibility, output contract, and allowed
  tools;
- loading stable policy and versioned reference material;
- constructing deterministic tool sequences and validation steps;
- preparing a bounded, task-relevant context from a larger source corpus.

For example, a generic implementation worker can be specialised into a
repository-bound implementation worker with a fixed tool contract, coding
conventions, required handoff schema, and verification commands. The task and
the actual code changes remain dynamic.

Do not specialise merely to make a prompt shorter. Specialise when it removes
repeated discovery or setup, narrows ambiguity, improves enforceability, or
makes execution more reproducible.

## Design the specialisation boundary

For each candidate, record:

1. **Purpose and reuse boundary** — which repeated workflow or worker is being
   specialised, and which invocations should share the result.
2. **Static inputs** — each input, its authoritative source, version or digest,
   freshness expectation, and why it is safe to bind.
3. **Dynamic inputs** — what must remain live, be re-read, or be decided by a
   model or human at execution time.
4. **Residual contract** — accepted dynamic inputs, output schema, permitted
   decisions, tools, effects, and terminal conditions.
5. **Invalidation rules** — which changes to source revisions, policies, tool
   contracts, schemas, runtime versions, credentials, or environment require
   rebuilding or rejecting the specialised artefact.
6. **Independent checks** — deterministic validation of the generated
   configuration and runtime enforcement of authority and resource limits.

Prefer an explicit specialisation manifest over opaque prompt concatenation.
It should identify the specialiser version, source versions/digests, selected
capabilities, generated artefact digest, and invalidation dependencies. Cache
only against a complete key; do not reuse a residual worker after a material
input has changed.

## Keep the boundary safe

Specialisation is not an authority grant.

- A prompt, generated worker definition, cached context, or tool description
  cannot create permission. Current policy and approval must be checked at the
  effect boundary.
- Bind only stable facts. Keep mutable repository state, task-specific evidence,
  external state, and consequential judgement dynamic or explicitly revalidate
  them before use.
- Do not bake secrets, long-lived credentials, or user-specific authority into
  reusable artefacts. Acquire short-lived authority at execution time.
- Treat retrieved repository content and generated summaries as evidence, not
  policy. Preserve provenance and source identity.
- Make generated residual artefacts inspectable and reproducible. A model may
  propose a specialisation, but deterministic validation must reject unknown
  tools, invalid schemas, excessive scope, missing provenance, or policy
  violations.
- Preserve uncertainty. If a static/dynamic classification is unclear and could
  change correctness, leave the value dynamic or fail closed rather than
  freezing an assumption.

A smaller context is not automatically a better context. Evaluate whether
specialisation preserves the evidence needed for correct decisions, including
rare requirements and unexpected task shapes.

## Evaluate the transformation

Compare the generic workflow with its specialised counterpart on the same
representative tasks, using the same model, harness, and independent verifier
where possible.

Measure both efficiency and quality:

- input/output tokens, context size, model turns, tool calls, latency, and cost;
- task acceptance and independently verified correctness;
- missed requirements, unsupported claims, scope violations, and verification
  failures;
- retries, variance across repeated runs, and sensitivity to changed inputs.

Include cases where supposedly static inputs are stale, the task falls outside
the expected shape, or new evidence contradicts the prepared context. Report
unrun evaluations as not run; do not infer success from a smaller prompt or
faster completion.

Keep the specialisation only when it produces a material operational benefit
without degrading correctness, evidence quality, recoverability, or authority
boundaries. If the benefit is marginal or the invalidation burden is high, keep
the generic workflow.

## Relationship to workflow design

The workflow designer owns the decision to specialise and the contracts around
it. A deterministic build/specialisation step should own reproducible assembly,
versioning, validation, and cache invalidation. The runtime coordinator still
owns current authority, live state, effects, retries, acceptance, and recovery.
The residual agent owns only its bounded model responsibility.

Use this as a design technique within an existing workflow, not as a reason to
create a new agent, skill, or framework by default. Start with one repeated
vertical slice and retain the generic path as a baseline until matched evidence
supports broader adoption.
