---
name: code-reconcile
description: Explicit /code-reconcile only. Purge dead code and slop; align construct names, requirements.md (+ linked requirements/), and code; resolve spec/code drift per authority and user policy.
---

# Code Reconcile

Sync `requirements.md`, linked `requirements/`, identifiers, and behavior. **Delete, don't abstract.** No drive-by refactors.

## Rules
- **Bloat/rename/dedupe:** No intended behavior change.
- **Drift:** May change behavior only if user picks **fix code** (below).
- **Semantic alignment:** Names match real data/responsibilities (files, types, functions, fields).
- **Specs:** Document real behavior; drop purged features; update renamed APIs in docs.
- **Verify:** `./gradlew test` (+ project build if required). Revert on failure unless failure is old behavior vs master spec — then fix tests/fixtures.

## Authority
- **`requirements.md`:** Master for product behavior, config, functional steps.
- **`requirements/*`:** Subsidiary. On conflict, master wins — update subsidiary or code to match master.
- **`README`, `.env.example`:** Sync when auth, env, or user-visible behavior changes.

## Drift (before editing mismatches)
Compare master + links to `src/main/java` and cited `sources/`, `prompts/` data.
- Slop / dead code / misnomers → code only.
- Undocumented valuable behavior → add to appropriate requirement doc.
- Spec vs code → user policy.
- Subsidiary vs master → align subsidiary to master.

**Ask once** if preference not stated:
1. **Docs only** — Specs describe current code; no spec-driven runtime changes (still purge slop/misnomers).
2. **Fix code (master spec clear)** — Implement unambiguous `requirements.md`; minimal diff; fix tests/fixtures; sync subsidiary docs; note `.docx`/cache/CLI/YAML impacts (`FORCE_CURSOR_REFRESH` if plan text fields changed).

## Targets
Slop (noise comments, internal defensive bloat, checker overrides). Dead code (unused imports/members/branches). Duplicate helpers → one canonical copy. Doc drift (per authority + policy). Misnamed files/modules, types, methods, and fields.

## Workflow
1. Read `requirements.md` + links; scan code for bloat/drift.
2. Confirm drift policy if needed.
3. Purge/rename/dedupe, then drift per policy.
4. Test (and build).
