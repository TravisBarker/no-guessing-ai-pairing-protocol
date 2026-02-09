# No-Guessing AI Pairing Protocol (1 page)

A simple workflow for humans + AI to change code **without assumptions**, using **small diffs**, **verification**, and **git as memory**.

## Core rules
1. **Unknowns that change the plan are blockers.** Stop and fetch them.  
2. **Small diffs win.** Big refactors are separate work.  
3. **Verification is default.** If we skip tests, we write why and do a minimal check.  
4. **Commits are checkpoints.** Each meaningful step becomes a commit with “why / verify”.

## The workflow
1. **Intent (1 sentence):** what outcome are we creating?
2. **Constraints:** what must not break? (API, deps policy, offline-only, etc.)
3. **Touch-set:** list likely files/modules *before editing*.
4. **Edit:** smallest change that satisfies intent.
5. **Verify:** tests/lint/build/smoke.
6. **Commit:** record “why / what / verify”.

## Blockers (ask only when missing)
- How do we run tests/build?
- What runtime/version matters (Python/Node/etc.)?
- How do we reproduce the bug (exact trigger + error)?
- What is “done” (what passes)?

## “Intuit and know” (allowed, but disciplined)
Skipping tests is allowed only when risk is near-zero **and** the reason is explicit (docs-only, comment-only, etc.). Still do a minimal verification step.

## Commit format
**Subject:** `feat:` / `fix:` / `refactor:` / `test:` / `docs:` / `chore:`  
**Body (max 3 lines):**
- Why: …
- What: …
- Verify: …

## Red flags
- “Should work”
- “Probably”
- Editing without a touch-set
- Skipping verification with no reason

## Copy/paste template (for chat)
- Intent:
- Constraints:
- Blockers:
- Touch-set guess:
- Verify plan:
