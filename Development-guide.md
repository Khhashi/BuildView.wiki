# Development guide

NEXFORM is currently a documentation and branding repository. There is no application code or local run command yet. This page explains how to follow the work and contribute while the foundation is being planned.

## Before contributing

1. Read the [[Roadmap|Roadmap]] and the relevant project document.
2. Check GitHub Issues for existing work or open an issue to discuss the proposed change.
3. Use licensed or synthetic IFC samples. Do not commit confidential building models, credentials or private project information.

## Pull request workflow

1. Fork the repository and create a focused branch.
2. Keep a pull request tied to one issue where practical.
3. Explain what changed and why, and update documentation affected by the change.
4. Add tests when application code becomes available and run all applicable checks.
5. Request review when the checks are complete.

The repository uses English for code, comments, commits, issues and pull requests. Keep geometry analysis separate from AI interpretation. See the [contribution guide](https://github.com/Khhashi/nexform/blob/main/CONTRIBUTING.md).

## When code is added

The README will gain setup instructions alongside the first implementation. The planned test strategy includes frontend unit and browser tests, Python API and geometry tests, and known IFC fixtures for intersections, clearances, units and coordinate transforms.

Do not invent a local setup from the proposed technology stack; use the commands documented in the README once they exist.

## Security and engineering review

Report vulnerabilities privately using the [security policy](https://github.com/Khhashi/nexform/blob/main/SECURITY.md). Do not upload private project files to an external service without authorization.

All engineering findings and AI-generated recommendations need independent verification by qualified engineering professionals. See [[Engineering review|Engineering-review]].