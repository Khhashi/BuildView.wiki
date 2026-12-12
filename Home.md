# NEXFORM

Welcome to the NEXFORM project wiki. NEXFORM is a planned BIM coordination platform for construction teams. It aims to make it easier to inspect IFC building models, find design conflicts and review model changes before construction.

> **Planning stage:** The repository currently contains project documentation and branding. The application has not been implemented yet; planned capabilities below are not available features.

## Start here

- [[Roadmap|Roadmap]] – proposed phases and MVP goals
- [[Architecture|Architecture]] – planned system components and design principles
- [[Engineering review|Engineering-review]] – how to treat analysis results and AI suggestions
- [[Development guide|Development-guide]] – how to follow the project and contribute

## Planned MVP

1. Open and inspect an appropriately licensed IFC sample model.
2. Navigate floors, disciplines and model objects.
3. Run deterministic geometric checks and compare model revisions.
4. Track findings as coordination issues.
5. Add AI-assisted explanations that refer to verified analysis results.

## Project documents

- [Development roadmap](https://github.com/Khhashi/nexform/blob/main/docs/ROADMAP.md)
- [Architecture](https://github.com/Khhashi/nexform/blob/main/docs/ARCHITECTURE.md)
- [Testing strategy](https://github.com/Khhashi/nexform/blob/main/docs/TESTING.md)
- [Deployment plan](https://github.com/Khhashi/nexform/blob/main/docs/DEPLOYMENT.md)
- [Contributing](https://github.com/Khhashi/nexform/blob/main/CONTRIBUTING.md)
- [Security policy](https://github.com/Khhashi/nexform/blob/main/SECURITY.md)

## Scope

The first release focuses on IFC inspection and coordination. Automated engineering approval, autonomous model editing and proprietary CAD integrations are outside the initial MVP.

All findings need to remain traceable to model objects and source data. See [[Engineering review|Engineering-review]] for the review principle.