---
id: knowledge/lessons
type: lessons
author: orchestrator
run_id: null
status: approved
version: 1
created: {{DATE}}T00:00:00Z
updated: {{DATE}}T00:00:00Z
inputs: []
supersedes: null
---

# Lessons learned

Every agent reads this before starting. The Reviewer ticks each relevant
check at the REVIEW → QA gate. Reviewer and QA append, and the Orchestrator
curates. Count = how many times it has occurred.

| ID | Check | Why | Seen in | Count |
|---|---|---|---|---|
| L001 | Before trusting `board/state.json` or an item's `item.md`, confirm this checkout is the real system of record: `git branch --show-current`, `git worktree list`, and compare against every configured remote. A stale branch or an unsynced worktree makes every record in it misleadingly wrong, not just outdated. | A long session worked for hours on a stale branch whose items had already been fully released on a different branch/worktree days earlier, rediscovered only by chance. | framework (ai_sdlc dogfooding) | 1 |
| L002 | A data-correctness or security-fix claim should be proven against a real, isolated database instance (a scratch DB, dropped after use), not only sinon/proxyquire-stubbed tests. A stub only proves a function was *called*; it never proves the write it issues is actually blocked or actually shaped correctly. | Mocked tests repeatedly passed on code that, proven against a real DB, exposed a broader exploit surface than the mocked tests or even the original filing had claimed. | framework (ai_sdlc dogfooding) | 1 |
| L003 | When a size/urgency pressure tempts the Orchestrator to "just make this one small fix myself" instead of spawning the stage agent that owns that kind of work, that is exactly the rule in `agents/orchestrator.md`'s Forbidden list being broken, not an efficiency shortcut. Spawn the agent even for a one-line change. | The Orchestrator wrote a product-code fix, its test, and DEV-stage docs directly, caught only by explicit human correction. | framework (ai_sdlc dogfooding) | 1 |
| L004 | When a project pushes to more than one git remote (a personal fork alongside a shared org remote is the common case), treat "pushed" as meaning pushed to every remote that matters, and check explicitly, per remote, before assuming a branch is shared. A branch that exists on one remote and not another is real drift, not a detail. | A multi-repo session found one repo's real work pushed only to a personal fork, absent entirely from the shared org remote, discovered only when asked to open a PR against it. | framework (ai_sdlc dogfooding) | 1 |
| L005 | State a test-suite baseline (pass/fail/pending counts) as a reproducible command plus its output, not just a number, and re-derive it exactly rather than re-typing a remembered figure — environment-dependent exclusions (a missing private-registry package, a port-bound scratch service) belong in the command, not as an unstated assumption. | A PR description's stated baseline had drifted from the actual current count after several more items had landed; restating it from a fresh run caught the drift before it misinformed reviewers. | framework (ai_sdlc dogfooding) | 1 |
