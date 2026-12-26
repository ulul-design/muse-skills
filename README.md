# Muse Skills

A small collection of reusable agent skills for doing creative and file work carefully: confirm scope before bulk changes, proof before long renders, test sites like a user, lock approved design parts, and package skills so others can reuse them.

## Skills

- [`bulk_scope_confirmation`](skills/bulk_scope_confirmation/SKILL.md) — Confirm the exact set, form and destination before bulk upload, deletion, packaging or rework, and resolve ambiguous referents.
- [`video_proof_before_render`](skills/video_proof_before_render/SKILL.md) — Proof-first video work: compare a short sample against the reference and reuse the original engine before a long render.
- [`interactive_site_preview_proof`](skills/interactive_site_preview_proof/SKILL.md) — Prove an interactive site preview like an end user on every page, mobile and desktop, before presenting or deploying.
- [`poster_revision_lock`](skills/poster_revision_lock/SKILL.md) — Revise a poster one named element at a time while every approved part stays frozen, proven against the last approved version.
- [`shareable_skill_package`](skills/shareable_skill_package/SKILL.md) — Package a workflow or skill so another person can save, install and use it, without personal data.

## Use

Copy a skill folder into your agent's skills directory (for Muse, `~/workspace/custom-skills/`), or point your agent at its `SKILL.md` and ask it to follow the skill for the matching task. Each skill is a single self-contained `SKILL.md` with no dependencies, accounts, or API keys.

## License

MIT — see [LICENSE](LICENSE).
