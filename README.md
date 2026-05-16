# claude-skills

Personal Claude skills. Source of truth for any skill installed into `~/.claude/skills/` via symlink.

## Layout

```text
claude-skills/
├── README.md
└── <skill-name>/
    └── SKILL.md             # required
    └── ...                  # optional scripts, references, assets
```

One directory per skill. The directory name must match the `name:` field in the SKILL.md frontmatter.

## Install

Each skill is symlinked individually into `~/.claude/skills/`:

```bash
mkdir -p ~/.claude/skills   # first time only
ln -s "$PWD/<skill-name>" ~/.claude/skills/<skill-name>
```

Edits to SKILL.md in the repo are picked up live — no re-install needed.

## Skills

| Name | Trigger | Purpose |
|------|---------|---------|
| `product-explore` | "help me think through this change", "I'm considering adding X", or any mulling-over of a not-yet-specified change to a personal project | Take a half-formed product idea through flesh-out → gap-hunt → red-team, ending in a markdown artifact suitable as input to spec-kit's `/specify` |
| `speckit-tdd-review` | After `/speckit-plan` and before `/speckit-tasks`, or "tdd review", "check test coverage in the plan", "audit the plan's tests" | Audit a spec-kit feature's test coverage against its requirements: map each FR / SC / acceptance scenario to a test in `plan.md`, flag gaps with regression risk in mind, and — after confirmation — surgically update `plan.md`. Requirements-coverage focus, not unit-test minutiae; accepts manual-walkthrough coverage where the project treats UI that way |

Add new rows as skills are added.

## Conventions

- **One skill per directory.** Don't bundle multiple skills in one folder.
- **SKILL.md is the entry point.** Frontmatter must include `name` and `description`. Description is what Claude matches against for auto-invocation — keep it specific.
- **Descriptions are load-bearing.** A vague description either under-triggers (the skill never fires when useful) or over-triggers (fires on everything). Iterate on them.
- **Prefer symlinks over copies.** Keeps the repo as the single source of truth. Copies go stale.
- **Don't symlink the whole `~/.claude/skills/` directory to this repo** — that would mix Claude-installed skills with repo-managed ones.

## Testing a skill

1. Save the skill here, symlink it into `~/.claude/skills/`.
2. Open Claude Code in a project where the skill would plausibly apply.
3. Use a natural phrasing that should trigger it (not the slash command — testing auto-invocation matters more than manual invocation).
4. If it doesn't trigger, tighten the description. If it triggers on irrelevant things, narrow the description.

## Notes

- Claude Code picks up SKILL.md edits live during a session, so iteration is fast.
- Skills in `~/.claude/skills/` are personal; skills in a repo's `.claude/skills/` are per-repo. This repo manages the personal set.
- For claude.ai (the web app), skills are managed separately via Customize > Skills and don't read from this repo. The same SKILL.md can be uploaded there as a convenience, but the filesystem behaviours (reading repo files, writing capture artifacts) only work in Claude Code.
