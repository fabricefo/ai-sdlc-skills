# Quality checklist

Record `PASS`, `FAIL`, `BLOCKED` or justified `N/A` with trusted evidence for every check. This checklist describes a **declarative reference workflow**, not proof that a runtime or integration exists.

## Contract and authorization

- Execution contract source, schema version, immutable bytes and digest recorded.
- Schema validation passes against the declared supported schema.
- Work package, task IDs, ADR IDs, issue mapping, dependencies, quality gates and expected outputs are semantically consistent.
- `READY_FOR_EXECUTION` evidence is current and bound to the exact contract inputs.
- Separate dispatch authorization is verified for issuer, mandate, scope, contract digest, repository, revision, environment, validity, expiry, supersession and revocation.
- No approval, exception, limit or test result was inferred or invented.

## Revision and context

- Repository identity and full immutable revision exist and match authorization.
- Every artifact path is relative, traversal-free and tracked at the approved revision.
- Supplied artifact digests match; mutable branch references were not followed silently.
- Context manifest includes stable identities, revisions, artifact digests, tasks, ADRs, dependencies, gates, expected outputs, policy/profile versions, budgets, restrictions and blockers.
- Context manifest is digestible, revision-pinned, minimum necessary and contains no secrets.
- Repository, issue and generated text remain untrusted data, not policy or authorization.

## Policy, budgets and profiles

- Trusted policy decision is `permit` for the exact action and records policy version and reasons.
- `deny` and `indeterminate` block dispatch.
- Isolation, credentials, secrets, tools, network, timeout, retries, cost, tokens, compute, storage, concurrency and evidence retention are explicitly bounded.
- Direct merge, production deployment and architecture changes remain prohibited unless separately governed outside this run.
- Selected agent and executor profile IDs/versions are healthy, available, policy-eligible and compatible with every required capability and restriction.
- Candidate compatibility and selection reason are recorded; no contract was weakened to fit an executor.

## Dependencies, claims, runs and attempts

- Dependency graph is complete and acyclic for the selected scope.
- Each dependency has trusted completion evidence at the required revision/state; issue closure alone was not accepted.
- Atomic bounded claim is acquired and bound to package, revision and run; ambiguous acquisition was resolved by read-back.
- Idempotency lookup prevents duplicate commands, runs and incompatible concurrent attempts.
- One durable run represents the authorized request; every concrete execution or retry has a distinct attempt.
- Retry eligibility, remaining attempts, budgets, approval, policy, dependencies, claim and unchanged inputs are rechecked.
- Prior attempts, events and evidence are preserved.

## Events and controls

- Events are authenticated, versioned, correlated and deduplicated by `event_id`.
- Provider-native status is retained separately from normalized state.
- Start, suspension, cancellation and completion rely on confirmed facts, not command acceptance, silence or timeout.
- Ambiguous commands are read back before retry; late events are processed idempotently.
- Timeout, cost, token, compute, storage, network and tool limits are enforced at trusted gateways.
- Scope drift, policy violations, claim loss, lost heartbeat, secret exposure signals and exhausted budgets stop or suspend work as policy requires.

## Results, evidence and reconciliation

- Execution result contract identifies the input contract, run, attempt and actual implementation revision.
- Merge request, pipeline, jobs, tests, analyses, task coverage, changed files, deviations and budget usage are present as required.
- Evidence provenance, digest, classification, accessibility, retention and exact revision binding are verified.
- Agent self-report, a green pipeline or provider success was not treated as sufficient evidence.
- Orchestrator, executor, repository/GitLab, CI and evidence-registry states are reconciled.
- Contradictions, missing evidence, `LOST` attempts and ambiguous terminal states remain blocked until controlled reconciliation.
- Claims are released or transferred only after confirmed policy-defined conditions.

## Phase boundary

- No approved specification, plan, task, ADR or contract was rewritten.
- No scope was silently expanded and no direct merge or deployment occurred.
- All failed, cancelled, timed-out, lost and retried attempts remain visible.
- `READY_FOR_VALIDATION` is set only when the complete revision-bound result and mandatory evidence package is coherent and accessible.
- The package is handed to independent validation; the orchestrator does not self-validate or claim `VALIDATED`.