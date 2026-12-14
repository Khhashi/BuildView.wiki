# Roadmap

BuildView is still in planning. This page shows the work we may do. None of these features are built yet. The plan may change after we test the technology.

## Phase 1 — Set up the project

- Set up the web app and automatic code checks.
- Build the main page, project menu and empty screens.
- Choose a sample IFC model that is free to use and record its source.

**Goal:** The app runs on a developer's computer and the checks pass.

## Phase 2 — Build the model viewer

- Open and show an IFC model.
- Let users rotate, zoom and select objects.
- Show object details and add filters for floors and building systems.

**Goal:** Users can explore a sample building model.

## Phase 3 — Check models

- Read IFC files and align their units and coordinates.
- First find areas that may have a clash, then check them more closely.
- Let users compare model versions and see what was added, removed or changed.
- Check results against sample models with known answers.

**Goal:** Users can repeat each check and see which model objects it concerns.

## Phase 4 — Add team tools

- Add project access rules, model storage and version history.
- Let teams track findings with a status, priority and comments.
- Link each finding to objects in the viewer.

**Goal:** Teams can review and track findings over time.

## Phase 5 — Add AI help

- Let AI use the checked model results.
- Let AI explain findings and draft reports with links to the affected objects.
- Test access rules and check that AI does not make claims without evidence.
- Require a qualified professional to check engineering advice.

**Goal:** AI explanations link back to model data and cannot change models on their own.

## Phase 6 — Prepare the first release

- Test the full process, from upload to report.
- Check project access, upload limits and data separation.
- Test with realistic building models.
- Launch a demo using a model that is free to use.
- Publish setup steps and known limits.

**Goal:** A working demo is available and its limits are clear.

## Not planned for the first release

The first release will not approve engineering work, edit models by itself or connect to paid CAD systems.

See the [full roadmap](https://github.com/Khhashi/BuildView/blob/main/docs/ROADMAP.md). Every task is a GitHub issue on the [Scrum board](https://github.com/users/Khhashi/projects/21).