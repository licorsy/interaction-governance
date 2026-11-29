# interaction-governance

Agent response format as a **single-owner convention**. The rules live here;
consuming repositories reference them and do not restate them.

Part of the Licorsy governance family, alongside
[`model-governance`](https://github.com/licorsy/model-governance) (model routing),
[`docs-governance`](https://github.com/licorsy/docs-governance) (document
consistency) and [`git-governance`](https://github.com/licorsy/git-governance)
(branch and merge policy). Same scaffold, different concern; see
[Repository shape](#repository-shape) for where it is lighter.

## Why it exists

The rules it now owns were previously spread across seven files — a global
config, a repository's agent instructions, a "canonical" reference nobody read
at runtime, and four paste destinations. They had already drifted: the closing
block existed in six of them but not in the one that declared itself canonical.

Single owner, mechanically enforced references, is the fix. It is the same
discipline `ENGINEERING-STANDARDS.md` (in `licorsy/.github`) applies to branch taxonomy —
*"deliberately not restated here"*.

## Install

```bash
claude plugin marketplace add licorsy/interaction-governance
claude plugin install interaction-governance@interaction-governance
```

Then open a **new session** — the skill listing is built at session start.

## What you get

| Component | Kind | Effect |
|---|---|---|
| `interaction-standard` | skill | The F1–F16 rules |
| `always-on.mjs` | SessionStart hook | Injects the rules into every session |
| `check-closing-format.py` | Stop hook | Blocks the one recurring closing defect |
| `tooling-catalog` | skill | Taxonomy and procedure for agent tooling |
| `inventory.sh` | script | Prints what is actually installed, from disk |

## The standard

[`standard/INTERACTION-STANDARD.md`](standard/INTERACTION-STANDARD.md) is the
**single source**. Sixteen rules in four groups — opening, body, closing,
language — plus a pre-send check.

Eight rules are adopted (four) or adapted (four) from
[`ayghri/i-have-adhd`](https://github.com/ayghri/i-have-adhd) (MIT). Its R10
(for the F13 block only) and its opt-in trigger are deliberately overridden; R1
and R3 only look like conflicts and are kept. The reasoning for every override is kept
in
[`reference/provenance.md`](skills/interaction-standard/reference/provenance.md)
— written down so it is not rediscovered as a bug later.

## Editing the standard

Edit **only** `standard/INTERACTION-STANDARD.md`, then:

```bash
node scripts/sync-platforms.mjs          # regenerate the platform mirrors
node scripts/sync-platforms.mjs --check  # what CI runs
```

Every mirror carries a `GENERATED — DO NOT EDIT` banner. CI fails if any mirror
drifts from the source, and if the generated skill exceeds **6144 bytes** — it
is injected into every session, so its size is a running cost, not a detail.

## Portability, stated honestly

The **source** is platform-neutral, and the source/mirror split exists so Codex,
Cursor and Gemini can be added by appending one entry to `TARGETS` in the
generator, without refactoring.

Today only the Claude Code mirror is generated. And **injection and
close-checking are Claude Code specific** — they are hooks. Other platforms can
receive the standard as an instruction file, which is delivery, not enforcement.
That gap is real and is not papered over.

## Not in this repository

The **inventory** of what is installed on a particular machine. `tooling-catalog`
carries the taxonomy and the procedure, which are true anywhere; a machine's
inventory is that machine's own business, and publishing it here would publish
it. `scripts/inventory.sh` reads the local truth and prints it for you to keep
wherever you keep such things.

## Repository shape

What this repository shares with the other governance plugins: the
`git-governance` scaffold (`AGENTS.md`, `CLAUDE.md`, `.pre-commit-config.yaml`,
`.github/workflows/pr-checks.yml` with the promotion guard, the docs-governance
check and `ci-security`, `.github/dependabot.yml`, `.claude/settings.json`), a
`.docgov.config.js`, and third-party actions pinned by commit SHA.

What is lighter, on purpose:

- **No `staging`.** Work merges into `develop`; `main` receives promotions from
  `develop` directly, and the promotion guard accepts nothing else. A
  plugin with one maintainer and a manifest check gains little from a second
  pre-release hop.
- **No floating `v1` tag and no `release-integrity`.** Consumers install the
  plugin from its marketplace by name, not through a `@v1` reference, so there
  is no tag contract to keep in step with `main`. `vX.Y.Z` tags still mark
  releases.
- **`plugin-load-check.yml`** validates the manifests and the plugin's own
  content on every push and pull request.

## License

MIT. See [`NOTICE`](NOTICE) for upstream attribution.
