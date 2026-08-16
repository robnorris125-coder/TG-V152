# Tennis Growth V152 Build Brief

## Objective
V152 is a stability and consolidation release, not a feature release.

## Protected baseline
V151 is the protected source. Existing approved behaviour must not regress unless explicitly replaced by an approved V152 correction.

## Protected product behaviours
- New-user and returning-user Home experiences.
- Four roles: Independent Coach, Head Coach / Director of Tennis, Business Owner / Operator, Chair / Committee Member.
- Role-specific Home wording and imagery.
- Core destinations use consistent names:
  - Solve a Problem
  - Find Opportunities
  - Review My Business
  - Understand My Numbers
- Business Profile remains a support function and does not repeat onboarding.
- Help Me Choose is a dedicated guided journey and must always reach a valid core destination.
- Help Centre is a dedicated help destination.
- Back returns to the actual previous state/page.
- Find Opportunities has role-specific opportunity choices and real assessments.
- Solve a Problem retains its working review path but stays simplified.
- Review My Business retains its working review engine but stays simplified.
- Understand My Numbers retains Quick Snapshot, optional Detailed Analysis, field-level validation and deterministic dashboard calculations.
- Expert Review remains an optional end point where human judgement adds value.
- Microphone behaviour and typed fallback remain protected.
- No unnecessary generative AI is required for deterministic navigation, stored state or calculations.

## V152 consolidation work
1. One authoritative navigation/history implementation.
2. One Help Centre implementation.
3. One Help Me Choose implementation.
4. One authoritative Home/role-state implementation.
5. One authoritative Find Opportunities assessment engine.
6. One authoritative Review My Business engine.
7. One authoritative Understand My Numbers engine.
8. Remove superseded controllers only after proving the replacement owns every required behaviour.
9. Remove dead routes, dead buttons and placeholders.
10. Ensure role changes propagate through imagery, wording, questions, metrics and saved state.
11. Ensure every visible control has a defined destination or action.
12. Keep every screen focused on one obvious next action.

## Explicitly out of scope
- New product features.
- New AI functionality.
- New core navigation areas.
- New monetisation features.
- Cosmetic redesign unrelated to an identified usability defect.
- Changes to protected behaviour simply to make the code look cleaner.

## Release gate
V152 is not a release until the complete regression matrix passes. JavaScript parsing alone is not acceptance.
