---
name: research-before-code
description: Research existing libraries, services, repository capabilities, standards, and proven implementation patterns before writing or proposing code. Use when a user requests a new feature, integration, utility, refactor, or technical solution and an existing solution might be reusable, adoptable, or better than custom code.
---

# Research Before Code

Make an evidence-based reuse decision before implementation. Treat “no code is better than no code” as a design constraint: first determine whether the need is already solved, partially solved, or best addressed by configuration or adoption.

## Workflow

1. Define the problem, constraints, success criteria, and non-goals. Identify the exact behavior that must change and the environments, licenses, security requirements, performance limits, and maintenance expectations that matter.
2. Inspect the current repository before searching externally. Find existing dependencies, abstractions, utilities, configuration, tests, and nearby implementations. Search for the requested behavior and its likely synonyms.
3. Search authoritative sources for existing solutions. Prefer official package documentation, source repositories, standards, vendor documentation, release notes, and maintained examples. Check current maintenance, compatibility, licensing, security posture, API stability, and adoption signals.
4. Compare candidates against the requirements. Distinguish “can technically do it” from “fits this codebase.” Record evidence, limitations, integration cost, migration risk, and unresolved questions.
5. Choose exactly one recommendation: **reuse**, **adopt**, **configure**, **build**, or **defer/decline**.
6. Stop before writing code unless the user explicitly authorizes implementation or the request already includes implementation after the research gate. If implementation is authorized, define the smallest change and explain why reuse or adoption is insufficient.

## Required research output

Return a concise research brief before implementation:

- Problem and constraints
- Repository findings
- Candidates considered, with links or file paths and evidence dates when relevant
- Fit/gap comparison
- Recommendation and why it wins
- Risks, license/security/maintenance concerns, and open questions
- If building: smallest viable scope and validation plan

Use a table for multiple candidates. Cite sources for time-sensitive or externally verifiable claims. Clearly label assumptions and unknowns; do not present popularity or search ranking as proof of suitability.

## Decision guardrails

- Do not invent a package, API, repository capability, benchmark, compatibility claim, or license.
- Do not add a dependency merely because it is convenient; account for transitive dependencies, update burden, binary size, runtime cost, and operational ownership.
- Reject abandoned, unmaintained, vulnerable, incompatible, or legally unsuitable options even if they solve the feature technically.
- Prefer the smallest stable surface: existing code, configuration, a maintained dependency, or a standard before bespoke code.
- For security, privacy, financial, medical, or production-critical work, raise the evidence bar and call out what must be verified by a responsible owner.
- If research is blocked, report the blocker and provide a bounded next step rather than silently guessing.

## Example prompt

“Before we build CSV export for this Dart app, research whether our current packages or a maintained package already support streaming, UTF-8/Excel compatibility, and large files. Do not write code yet. Recommend reuse, adoption, configuration, or a small custom implementation.”
