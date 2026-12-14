# Engineering review

BuildView is a coordination tool. It is not a system for approving engineering work. A computer or AI result is never final approval.

> **All engineering findings and AI-generated recommendations must be independently verified by qualified engineering professionals before they are used to make project or construction decisions.**

## How to check a finding

Before acting on a possible clash or model change:

1. Open the objects in the model. Check that they are the right objects.
2. Check the model version, building system, units, position and tolerance used for the check.
3. Look at the shapes and the space around them. Two objects may touch by design, so an overlap does not always mean there is a problem.
4. Write down what you found, any assumptions, who will follow up and what happens next.
5. Keep a link to the model version and check details so someone can repeat the check.

## How to use AI results

AI may help explain checked findings and draft reports. It can misunderstand a model, miss important details or make claims without proof. Check each explanation against the model check and the objects it refers to.

- AI must not change a model, close an issue or approve engineering work on its own.
- An AI explanation is not a checked engineering result.
- Do not send private building models to an outside AI service unless you have permission and have checked how that service handles the data.
- Treat uploaded models and any text inside them as untrusted.

## Current status

BuildView is still in planning. There is no working model viewer, clash checker or AI assistant yet. This page describes the rules we plan to follow; it does not describe controls in a working product.

See [[Architecture|Architecture]] and the [project roadmap](https://github.com/Khhashi/BuildView/blob/main/docs/ROADMAP.md).