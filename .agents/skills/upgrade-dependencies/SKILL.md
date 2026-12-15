---
name: upgrade-dependencies
description: Inventory or upgrade NuGet, browser asset and GitHub Actions dependencies in relewise-tools-blazor-apps. Use for dependency audits, refreshes and upgrade PRs. Explicit upgrades include validation and shared Trello delivery by default.
---

# Upgrade dependencies

## Upgrade scope and delivery

An explicit upgrade invocation authorizes Trello, commit, push and PR creation by default. Never publish packages, merge or deploy. Respect narrower requests.

- Inventory or audit only: run read-only checks and stop before Git changes or external writes.
- Local only: skip both handoffs, Trello and remote Git operations. Discover, apply and validate changes within the requested local scope, then report and stop.
- Resume: verify the existing task, branch, diff and card. Preserve their identifiers and unrelated work. Continue at the first unfinished step, including validation and delivery even if the updated branch now looks current. Skip fresh-run preflight, discovery and branch creation.

### New upgrade

1. Apply repository preflight within scope. When a card is supplied, invoke **Start work** in the global `$deliver-pr-with-trello` skill with that card before discovery.
2. Check for eligible updates without changing tracked files, using the policies below. Report failed discovery as incomplete. If no updates qualify, record the result on any supplied card and stop without creating a card, branch or PR.
3. For eligible changes, resolve the run identity before creating anything. Check local and remote branches and all PRs including closed ones. If no card was supplied, invoke **Start work** now. Check matching cards for this repository before creating a new one. Resume a confirmed unfinished run or use the resolved identity for a new run. Require a card before implementation and for every PR.
4. Create the selected branch before editing. Apply the repository upgrade rules and validation below.

Use the local start date. Use `chore/upgrade-dependencies-yyyyMMdd`, PR title `chore: upgrade dependencies (yyyy-MM-dd)` and new card title `Upgrade dependencies (yyyy-MM-dd)` with the shared routing prefix. For another independent run that day use the next unused sequence across branches, PRs and cards, e.g. branch ending `-2` and both titles ending `(2026-12-15 #2)`. Never overwrite an existing branch.

### Delivery

After validation, review the diff. Pass only intended dependency and compatibility changes to **Deliver work** in `$deliver-pr-with-trello`, targeting `main`. Supply versions before and after, fixes, deferrals with reasons and validation results for the card and PR. Let the global skill own delivery and review. Report the branch, card and PR links when created.

If the global skill is unavailable, stop before the first required handoff. Ask the user to sync the shared OneDrive folder `Development/Codex/.agents/skills/deliver-pr-with-trello` and expose it globally. On Windows, a directory junction at `$CODEX_HOME/skills/deliver-pr-with-trello` (default `~/.codex/skills/deliver-pr-with-trello`) can point to their local synced skill folder containing `SKILL.md`. Reload skills and resume. Never bypass the handoff.

Read the root `AGENTS.md`. Honor the user's package exclusions and delivery scope. An inventory does not require a Trello card, branch changes, or publication.

MessagePack policy: keep the 2.x major line. Do not upgrade to 3.x during dependency upgrades. Report any remaining advisories or newer-major recommendations without overriding this policy.

## Repository checks

1. Inspect the working tree and package declarations. For implementation, work on a focused chore branch within the user's authorized Git scope; preserve unrelated work. Reuse a branch already created for the task rather than forcing a return to main.
2. Run `dotnet list relewise-tools-blazor-apps.sln package --outdated --include-transitive --format json` and `dotnet list relewise-tools-blazor-apps.sln package --vulnerable --include-transitive`. Query prerelease-only packages explicitly: the stable outdated report can say "Not found" even when the installed alpha is the newest release.
3. Review current release notes and compatibility before selecting versions. Keep ASP.NET packages aligned with the target framework, and preserve any explicit version-range policy. Relewise upgrades must be an explicit part of the requested scope; otherwise preserve `Relewise.*` versions. Do not import package exclusions from other repositories.
4. Update direct packages and review transitive changes. Do not add overrides for every old transitive package merely to make an outdated report empty. Direct overrides are appropriate for APIs used by this application or concrete security/compatibility needs, subject to the MessagePack policy above. Validate the SDK's serialization contract when updating serializer dependencies; a successful build is insufficient, and same-version round trips do not establish cross-version interoperability.
5. Check the SDK in `global.json`, GitHub Actions versions in `.github/workflows`, bundled Bootstrap CSS/source map, and bundled Popper JS/source map documented in `THIRD-PARTY.md`. There is no npm application or npm lockfile to regenerate.
6. Run a Release build as needed. You may run the specific tests you add using a focused filter or command, following `AGENTS.md`. Running other unit/component tests, script tests, the full suite, or AOT publish requires an explicit user request; report unverified compatibility when relevant. Exercise affected UI paths and external CDN functionality when relevant. Add regression tests for actual upgrade fallout; avoid broad refactoring.
7. Re-run outdated and vulnerability reports. Record before/after versions, unchanged Relewise packages, prerelease-only packages, intentional skips, unresolved advisories, and validation results. Never hide audit warnings to declare success.
