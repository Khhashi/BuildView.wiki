# BuildView

BuildView is a planned tool for construction teams. It aims to help people view 3D building models, find possible design clashes and review model changes before construction.

**[Scrum board](https://github.com/users/Khhashi/projects/21)** · [Source code](https://github.com/Khhashi/BuildView) · [README](https://github.com/Khhashi/BuildView#readme)

> **Planning stage:** This repository has documents and branding only. The app is not built yet. Everything described here is a plan.

## Start here

- [[Roadmap|Roadmap]] – see the planned work
- [[Architecture|Architecture]] – see the planned parts of the system
- [[Engineering review|Engineering-review]] – learn how people should check results and AI suggestions
- [[Development guide|Development-guide]] – learn how to follow the work and contribute

## First release goals

1. Open and inspect an IFC building model that is licensed for use.
2. Browse floors, building systems and model objects.
3. Check for clashes and compare model versions.
4. Track findings as team issues.
5. Let AI explain checked findings, with links to the model data.

## Project documents

- [Roadmap](https://github.com/Khhashi/BuildView/blob/main/docs/ROADMAP.md)
- [Architecture](https://github.com/Khhashi/BuildView/blob/main/docs/ARCHITECTURE.md)
- [Testing](https://github.com/Khhashi/BuildView/blob/main/docs/TESTING.md)
- [Deployment](https://github.com/Khhashi/BuildView/blob/main/docs/DEPLOYMENT.md)
- [Contributing](https://github.com/Khhashi/BuildView/blob/main/CONTRIBUTING.md)
- [Security](https://github.com/Khhashi/BuildView/blob/main/SECURITY.md)

## What is outside the first release?

The first release will not approve engineering work, edit models on its own or connect to paid CAD systems.

Every finding should link to the model objects and data it came from. See [[Engineering review|Engineering-review]] for how results should be checked.