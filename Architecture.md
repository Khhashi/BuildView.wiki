# Architecture

This is a proposed architecture, not an implemented application design. The repository currently contains planning documents only.

## Planned components

| Component | Responsibility |
|---|---|
| Web workspace | Model viewing, project navigation and coordination issues |
| IFC viewer | Inspect geometry, floors, disciplines and object properties |
| Geometry engine | Parse IFC, normalize units and coordinates, detect clashes and compare revisions |
| API | Project access, model versions, analysis jobs and findings |
| Storage | Authorized model files, metadata and issue history |
| AI assistant | Explain verified findings and draft reports with source references |

## Proposed flow

1. A project member uploads an authorized model version.
2. The analysis service parses the IFC and records units and coordinate transforms.
3. Deterministic checks find candidate conflicts using configured tolerances.
4. Findings keep references to the source model and affected objects.
5. Reviewers inspect each result in the 3D viewer and track it as a coordination issue.
6. AI may explain structured findings, but does not approve engineering decisions or modify the model.

## Design principles

- Prefer open IFC standards and preserve stable model identifiers.
- Separate deterministic geometry checks from AI interpretation and presentation.
- Use broad-phase screening before precise intersection checks.
- Make tolerances and assumptions explicit so results can be reproduced.
- Isolate project data and treat uploaded files as untrusted input.
- Require qualified human review for engineering findings and recommendations.

## Implementation order

The proposed sequence is foundation and sample data, model inspection, geometry checks and revision comparison, issue tracking and storage, then AI-assisted explanations and secure deployment.

See the [full architecture document](https://github.com/Khhashi/nexform/blob/main/docs/ARCHITECTURE.md) for the system diagram and technical decisions. See [[Engineering review|Engineering-review]] for the human-review requirement.