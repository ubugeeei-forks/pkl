# Documentation Refresh Proposal

## Why This Change

The current documentation is difficult to learn from:

- The top-level navigation is organized around internal categories instead of user goals.
- `Introduction`, `Tutorial`, `Language Reference`, and `Standard Library` feel disconnected, so first-time users do not know what to read next.
- The distinction between conceptual docs, language reference, and API/package docs is weak.
- Important workflows such as install -> first module -> reuse -> deeper reference are not visible from the landing page.
- Tooling, bindings, and examples exist, but they are not grouped in a way that helps users choose the next step.

## What This PR Does

- Reorganizes the docs navigation around `Get Started`, `Learn Pkl`, and `Reference`, following the React docs pattern of separating learning material from reference material.
- Replaces the home page with a task-oriented landing page.
- Adds a `Get Started` page and a hands-on `Quickstart`.
- Adds `Learn Pkl` and `Reference` hub pages that explain where concepts, tutorials, API docs, tools, and bindings live.
- Turns the language reference into a small hub plus topical pages, so day-to-day reference use does not depend on a single oversized page.
- Expands the Standard Library, Tools, and Language Bindings hub pages so the reference surface is easier to browse.
- Updates the repository README so users landing on GitHub see the new documentation entry points first.

## Intended Outcome

- New users can get from installation to a working example without guessing.
- The docs now provide a clearer progression from onboarding to concepts to exact reference.
- API docs and package docs are easier to discover.
- The site has a stronger foundation for future tutorial, how-to, and reference improvements.

## Follow-Up Work

- Break the language reference into smaller topical pages instead of keeping it as a single monolithic document.
- Add more task-oriented how-to guides for common workflows such as packaging, testing, code generation, and embedding.
- Improve the standard library landing page with more curated module overviews and examples.
- Add stronger cross-links between package docs and conceptual documentation.
