# AGENTS.md — zrDroid cross-repository policy

## Scope and authority

This is the canonical, binding Git provenance and upstream-integration policy for **all repositories and maintained branches in the zrDroid organization**, including device, common, kernel, vendor, HAL/hardware, platform, application and build forks, and future zrDroid repositories. The shared vendor fork is the stable location for this cross-project policy; it does not extend any individual device's hardware or source scope. Read this file before planning, reviewing or publishing work in any zrDroid repository, even if a local AGENTS.md is absent. Follow all applicable project-specific instructions; resolve any conflicts with the owner. Stability → Correctness → Performance → Features. KISS.

## Binding Git and upstream rules (all zrDroid repositories)

- Use native `git cherry-pick -x <upstream-commit>` for third-party commits. Preserve the upstream author identity, author date and original commit message; only the normal provenance trailer (and explicitly documented conflict resolution when necessary) may be added. Do not recreate another author's commit using the GitHub API or publish it under the owner’s name. Keep original upstream commits distinct from zrDroid-authored adaptations.
- Integrate upstream updates through `git rebase` onto the selected upstream branch/revision. Prefer clean, linear history. Preserve the original functionality and intent during conflict resolution; verify affected changes rather than silently dropping or changing them. Do not amend imported commits to hide their provenance.
- Prefer GitHub **Rebase and Merge** when merging an authorized PR; unnecessary merge commits and squash merges are not preferred. Keep coherent, reviewable commits and dependencies. Explicit owner approval is required before merging, building, or rewriting published history; already merged history must not be rewritten without separate express approval.
- Coordinate any necessary rewriting of published review branches or upstream rebases with the owner in advance. Push a rewritten ref only with native `git push --force-with-lease` (prefer an exact expected remote head: `--force-with-lease=refs/heads/<branch>:<expected-sha>`). Never use plain `--force`; stop if the lease fails or the branch changed unexpectedly.
- Verify original authorship, author dates, commit messages and `-x` trailers (e.g. `git show --format=fuller`), and the affected code/patch identity. Preserve existing behavior; record any unavoidable rebase/cherry-pick adaptations honestly.
- If authenticated native Git transport is unavailable, stop before attempting a third-party commit import or a history rewrite. Give the owner the exact native Git commands and expected refs/SHAs. Do not use the GitHub API as a substitute for native provenance-preserving operations. Own, independently authored changes remain separate.

## Project-specific rules

- [land project policy](https://github.com/zrDroid/android_device_xiaomi_mithorium-common/blob/a17/master/AGENTS.md)
- [sweet project policy and checklist](https://github.com/zrDroid/device_xiaomi_sm6150-common/blob/seventeen/AGENTS.md)
- [Spacewar device policy](https://github.com/zrDroid/device_nothing_Spacewar/blob/lineage-24.0/AGENTS.md) (after approved Device integration).

These policies remain device-scoped; the Git rules above apply everywhere. Existing shared vendor/debloat choices and all current project approvals remain unchanged. No source, configuration or build change is authorized by this document alone.
