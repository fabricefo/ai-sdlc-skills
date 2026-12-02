# Status model

Track readiness per feature, publication per work package, execution per attempt, and release per lot. Do not collapse these into one mutable label. GENERATED and ALREADY_EXISTS are generation outcomes, not readiness. DRAFT, NEEDS_CLARIFICATION, BLOCKED, NEEDS_REWORK are non-ready states. Successful readiness states are defined in quality-gates.md. Execution states: QUEUED, IN_PROGRESS, FAILED, CANCELLED, READY_FOR_VALIDATION. Validation states: VALIDATED, FAILED, BLOCKED, NEEDS_REWORK. Release recommendation: GO, NO_GO, CONDITIONAL_GO. Conditional GO does not authorize release until conditions are verified.

Any changed input revision invalidates affected approvals until reviewed. A retry creates a new attempt; preserve previous evidence. GitLab labels are projections, not proof of readiness. A lot is ready only when every required feature and integration gate passes.
