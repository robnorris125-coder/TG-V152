# Tennis Growth V152 Release Gate

For EACH of the four roles, test both fresh-user and returning-user states where applicable.

## Home
- Home renders with no blank state.
- Correct role name, wording and photography.
- All four core cards open the correct destination.
- Returning user can continue the correct role-specific previous work.
- Switching role changes content and does not leak another role's saved state.

## Navigation
- Sidebar naming matches Home naming.
- Business Profile opens Business Profile directly.
- Understand My Numbers has a matching destination.
- Every Back control returns to the actual previous state.
- Refresh does not create a blank or leaked screen.

## Help Me Choose
- Opens from every visible trigger.
- Three questions render.
- Each answer path can complete.
- Recommendation always maps to one of the four core destinations.
- Recommendation button opens that destination.
- Back returns to the actual origin.

## Help Centre
- One Help Centre implementation only.
- Every visible Help destination works.
- Back returns to the actual origin.
- Help content never leaks onto normal pages.

## Solve a Problem
- Role-specific wording and image.
- Inputs work.
- Typed input works.
- Microphone start/stop/failure/fallback behaviour works.
- Review action works.
- Expert Review route works.

## Find Opportunities
- Correct five role-specific opportunity choices.
- Correct role-specific imagery/copy.
- Every card opens a real assessment.
- Every assessment accepts input.
- Review/result action works.
- No placeholder assessment.
- Expert Review route works.
- Back returns to opportunity choices.

## Review My Business
- Role-specific wording and image.
- Choose area works.
- Questions render.
- Results render.
- Expert Review works.
- Back follows the actual journey.

## Understand My Numbers
- Quick Snapshot required fields render.
- Detailed Analysis is optional.
- Valid Quick Snapshot calculates.
- Invalid conflicting capacity data highlights exact fields in red.
- Error copy explains the correction.
- Detailed values unlock deeper utilisation/capacity results.
- Dashboard renders.
- Baseline saves.
- Later snapshot can compare with prior snapshot.
- Expert Review works.

## Global
- No blank screens.
- No dead visible buttons or links.
- No duplicate visible Help/chooser UI.
- No cross-role data leakage.
- No console-blocking JavaScript syntax errors.
- All protected V151 behaviours remain intact.

Any protected-function failure blocks release.
