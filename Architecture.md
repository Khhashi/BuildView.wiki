# Architecture

This is a plan for how BuildView could be built. The app has not been built yet.

## Planned parts

| Part | What it does |
|---|---|
| Website | Shows models, projects and team issues |
| IFC viewer | Lets users explore model shapes, floors, building systems and object details |
| Model checker | Reads IFC files, matches units and positions, finds clashes and compares versions |
| API | Manages project access, model versions, checks and findings |
| File storage | Keeps model files and project history safe |
| AI helper | Explains checked findings and helps draft reports with links to the model |

## How it could work

1. A team member uploads a model they are allowed to use.
2. The model checker reads it and matches its units and position.
3. Fixed geometry checks look for possible clashes using clear tolerance settings.
4. Each finding links to the model version and objects involved.
5. A team member reviews the finding in the 3D viewer and tracks it as an issue.
6. AI may explain the checked result, but it cannot approve engineering work or change the model.

## Main rules

- Use the open IFC format and keep each model object's ID when possible.
- Keep geometry checks separate from AI and the user interface.
- First scan for possible clashes, then check them more closely.
- Show the settings used so a check can be repeated.
- Keep each project's files separate. Treat uploaded files as untrusted.
- Ask a qualified professional to review engineering findings and advice.

## Build order

First set up the website and sample model. Then add model viewing, geometry checks, version comparison, issue tracking, storage and AI explanations.

See the [full architecture plan](https://github.com/Khhashi/BuildView/blob/main/docs/ARCHITECTURE.md) and [[Engineering review|Engineering-review]].