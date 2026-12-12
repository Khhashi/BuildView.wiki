# Roadmap

This roadmap describes proposed work. NEXFORM is currently at the planning stage; none of these product phases are implemented yet. Scope and order may change as technical validation progresses.

## Phase 1 — Project foundation

- Set up the web application, linting, tests and continuous integration.
- Build the application shell and useful empty states.
- Select an appropriately licensed IFC sample model and document its source.

**Exit goal:** The application runs locally and automated checks pass.

## Phase 2 — BIM model viewer

- Load and display an IFC model.
- Add orbit, zoom, object selection and property inspection.
- Add floor and discipline filters.

**Exit goal:** A user can inspect and navigate a sample building model.

## Phase 3 — Model analysis

- Parse IFC files and normalize units and coordinates.
- Add broad-phase screening and precise geometric checks with configurable tolerances.
- Compare revisions and identify added, removed and modified elements.
- Validate results against known sample cases.

**Exit goal:** Findings are reproducible and traceable to model objects.

## Phase 4 — Coordination workspace

- Add project access controls, model storage and version history.
- Track findings as issues with priority, comments and status.
- Link findings to objects in the viewer.

**Exit goal:** Project members can review findings across sessions.

## Phase 5 — AI assistant

- Connect AI to validated analysis tools.
- Explain findings using structured evidence and draft reports with object references.
- Test permissions, untrusted input and unsupported claims.
- Keep engineering recommendations subject to qualified human review.

**Exit goal:** AI output can be traced to verified model data and does not silently change models.

## Phase 6 — MVP release

- Validate the complete upload-to-report workflow.
- Test access controls, upload limits and isolation between projects.
- Measure performance on representative models.
- Deploy a demo using licensed sample data and document limitations.

**Exit goal:** A working demo is available with known limits clearly described.

## Out of scope for the first release

Automated engineering approval, autonomous model editing and proprietary CAD integrations are outside the initial MVP.

See the [full roadmap](https://github.com/Khhashi/nexform/blob/main/docs/ROADMAP.md) and track implementation work in GitHub Issues.