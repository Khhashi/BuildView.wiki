# Engineering review

NEXFORM is intended to support coordination work. It is not an engineering approval system, and automated output must never be treated as a signed-off design decision.

> **All engineering findings and AI-generated recommendations must be independently verified by qualified engineering professionals before they are used to make project or construction decisions.**

## Review a finding

Before acting on a clash or model-change finding:

1. Open the affected elements in the model and confirm that the object references point to the expected items.
2. Check the model version, discipline, units, coordinate system and analysis tolerance.
3. Inspect the geometry and surrounding context. A geometric intersection may be intentional, or may not represent a real construction issue.
4. Record the review outcome, assumptions, owner and next step in the coordination issue.
5. Keep the source model version and analysis details traceable so the finding can be reproduced.

## Treat AI output carefully

AI can help summarize validated findings and draft reports. It can misunderstand geometry, omit context or state unsupported conclusions. Reviewers should be able to trace each explanation to the analysis result and affected model objects.

- AI must not silently edit models, close issues or approve engineering work.
- Do not present an AI explanation as an independently verified analysis.
- Do not upload confidential project models to an external AI provider unless project authorization and provider data handling have been reviewed.
- Treat uploaded models and embedded text as untrusted input.

## Project limitation

NEXFORM is still in planning. The current repository does not contain a working viewer, clash detector or AI assistant. This page describes intended review principles, not current product controls.

See [[Architecture|Architecture]] and the [project roadmap](https://github.com/Khhashi/nexform/blob/main/docs/ROADMAP.md).