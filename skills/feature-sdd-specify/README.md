# Feature SDD Specify — v2.0

Install the entire `feature-sdd-specify` folder in the skill directory supported by your agent (e.g. `.agents/skills/` or `.claude/skills/`, depending on client). Replace the prior version after preserving local customizations. Requires repository access and installed Spec Kit instructions/templates. No bundled executable scripts.

## Lot mode

```text
Use the feature-sdd-specify skill.
MODE: LOT
LOT_NUMBER: 01
EXPECTED_SCOPE: F001–F010
EXPECTED_COUNT: 10
Generate all independent functional specifications and consolidated reports.
Stop before technical planning.
```

## Feature mode

```text
Use the feature-sdd-specify skill.
MODE: FEATURE
LOT_NUMBER: 01
FEATURE_ID: F001
Generate only this feature's functional specification and requirements checklist.
Update the lot reports without modifying other features.
```

MODE is optional: FEATURE_ID selects a single feature; LOT_NUMBER alone selects a lot. FEATURE_ID alone is accepted if uniquely identifiable. Expected scope/count are optional checks.

## Resume

```text
Use feature-sdd-specify.
LOT_NUMBER: 02
FEATURE_ID: F013
CLARIFICATION_ANSWERS:
- Q-001: [approved answer]
Authorize updating the existing draft for F013 only.
Recheck readiness and update the lot reports.
```

## Boundaries

This version follows the nine-section batch specification prompt, supports targeted feature generation, and stops at readiness for plan. Batch orchestration and reports are project conventions, not guaranteed native Spec Kit functionality. Agent/version compatibility and real repository execution remain untested. No technical plan, tasks, code or implementation validation is generated.
