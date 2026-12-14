# Development guide

BuildView currently has documents and branding, but no app code. There are no local setup steps yet. This page explains how to follow the work and contribute.

## Before you contribute

1. Read the [[Roadmap|Roadmap]] and the document about your change.
2. Find the task on the [Scrum board](https://github.com/users/Khhashi/projects/21), or open a new issue to discuss new work.
3. Use made-up IFC models or models with a license that allows this use. Do not commit private building files, passwords or project data.

## Open a pull request

1. Fork the repository and make a branch.
2. Keep each pull request focused on one issue, with about 150–200 lines of code. If an issue needs more, split it into smaller sub-issues first.
3. Explain what changed and why. Update related documents.
4. Add tests when app code exists. Run the checks that apply.
5. Ask for review when the checks pass.

Use English for code, comments, commit messages, issues and pull requests. Keep model checks separate from AI explanations. See the [contribution guide](https://github.com/Khhashi/BuildView/blob/main/CONTRIBUTING.md).

## When the app is built

Setup steps will be added to the README with the first app code. Planned tests include website tests, Python API and geometry tests, and IFC sample models with known results.

Do not guess how to run the app from the planned technology list. Use the commands in the README when they are added.

## Security and engineering checks

Report security problems privately using the [security policy](https://github.com/Khhashi/BuildView/blob/main/SECURITY.md). Do not share private building files with outside services without permission.

All engineering findings and AI-generated recommendations must be checked independently by qualified engineering professionals before they are used for project or construction decisions. See [[Engineering review|Engineering-review]].