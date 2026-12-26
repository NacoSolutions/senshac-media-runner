# Senshac Media Runner

This focused repository owns the rootless media-processing image, its command
contract, R2 transfer helpers, and publication workflow. It does not own Astro
components, Tina content, layout loading policy, Instagram scheduling, or the
canonical Senshac tracker.

Build and test image changes locally before publishing. The ownership and CLI
contract is documented in `docs/media-runner-contract.md`. Consumers must pin a
verified digest; never change a checked-in consumer to `latest`.

## Bounded work

- Keep each change focused on the requested media-runner contract, image, transfer helper, or publication workflow.
- Read `docs/media-runner-contract.md` before changing behavior, and preserve the ownership boundary described there.
- Do not change Astro/content, scheduling, or canonical tracker concerns in this repository.
- Preserve tracker state and `.seeds/issues.jsonl` unless the task explicitly requests tracker work.
- Use the positive bounded-task workflow in `.agents/skills/bounded-warren-task/SKILL.md`: limit the file set, validate the requested surface, inspect the diff, and commit the result.

## Seeds and Mulch

- Start work with `sd prime` for tracker context, then use `sd ready` for unblocked work; do not mutate tracker state for documentation-only work unless requested.
- Capture durable project knowledge with `ml record <domain> --type <type> "..."`; run `ml prime` before and during work when existing expertise may apply.
- Keep `.seeds/`, `.mulch/`, and `.gitattributes` changes in the same commit as related setup or workflow changes.
- On onboarding, run `sd prime`, `sd ready`, and `ml prime --all`; create a focused local Seed before implementation when tracker changes are in scope.
- Before handoff, run `sd doctor` and `ml validate`; record durable media-runner conventions with `ml record media-runner` when new reusable knowledge was discovered.

## Validation and publication

- Run the focused configuration or documentation validation for guidance changes.
- Run `bun test && bun run typecheck` before handoff; build and test image changes locally before publishing.
- Consumers must pin a verified image digest. Never use `latest` in checked-in workflow or consumer configuration.

## Repository-local skills

Use these concise skills for the matching work surface:

| Skill | Use when |
| --- | --- |
| [`senshac-agent-principles`](.agents/skills/senshac-agent-principles/SKILL.md) | Every task; apply the portable principles for direct, specific, positive, defensive, gentle, token-efficient work. |
| [`git-workflow`](.agents/skills/git-workflow/SKILL.md) | Starting, reviewing, committing, or handing off any change. |
| [`terrarium-triage`](.agents/skills/terrarium-triage/SKILL.md) | Select one owned, unblocked Seed from the canonical Senshac graph before implementation. |
| [`media-runner-operations`](.agents/skills/media-runner-operations/SKILL.md) | Process, transfer, validate, or publish media-runner images and outputs. |
| [`terrarium-triage`](.agents/skills/terrarium-triage/SKILL.md) | Select one owned, unblocked Seed from the canonical Senshac graph before implementation. |
| [`security-review`](.agents/skills/security-review/SKILL.md) | Reviewing runner boundaries, credentials, mounts, digests, or transfer guidance. |
| [`dependency-hygiene`](.agents/skills/dependency-hygiene/SKILL.md) | Evaluating dependency or lockfile changes, especially when the task should remain dependency-free. |
| [`verification-before-completion`](.agents/skills/verification-before-completion/SKILL.md) | Before completion; run bounded docs/config checks, quality gates, tracker health, and final diff checks. |
| [`bounded-warren-task`](.agents/skills/bounded-warren-task/SKILL.md) | Any focused Warren task that needs explicit scope and a clean handoff. |

## Portable rules and CLI skills

Load `.agents/rules/` for Caveman ultra, direct execution, positive phrasing,
defense in depth, gentle coding, token economy, and llm-shorthand. Load
`instruction-specificity.md` when authoring agent guidance. Use the local
`seeds-cli`, `mulch-cli`, `warren-operations`, and
`verification-before-completion` skills for tracker, expertise, Warren, and
completion work. Load role-specific skills for the implementation surface.

## Agent skills

### Issue tracker

Issues, specs, and plans are tracked git-natively in Seeds (`sd`, `.seeds/`), analyzed and prioritized across dependency graphs with Terrarium (`tr` / `terrarium`), and paired with Mulch (`ml`, `.mulch/`) for structured expertise, decisions, and outcomes. See `docs/agents/issue-tracker.md`.

### Triage labels

Default five-role triage label vocabulary (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`) applied via `sd label` and ranked with `tr triage` / `tr priority`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context layout (`GLOSSARY.md` + `docs/adr/` at the repo root), paired with Mulch (`ml prime` / `ml query` / `ml record`) for structured conventions and decisions. See `docs/agents/domain.md`.
