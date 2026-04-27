# Delfini GitHub Action

Checks whether a PR's code changes contradict the project's source-of-truth documentation and posts a structured review comment.

See [`action.yml`](./action.yml) for the full input/env reference.

## Using the action

Pin to a released major tag in your workflow:

```yaml
- name: Run Delfini
  uses: delfini-org/delfini@v1
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
    LLM_API_KEY: ${{ secrets.LLM_API_KEY }}
    LLM_PROVIDER: anthropic
  with:
    docs_path: docs
    enforcement: warning
```

`main` contains source only — the compiled `dist/` bundle is attached to release tags (`v1`, `v1.2.3`) by the release workflow. Do not pin to `@main`.

## Releasing

1. Merge changes to `main`.
2. Cut a release: `gh release create v1.2.3 --generate-notes`.
3. The `Action — Release` workflow (triggered on `release: published`) builds `dist/`, commits it onto the tag, and force-moves the floating major tag (`v1`).

Verify: `git ls-tree v1.2.3 apps/action/dist` shows files; `git ls-tree main apps/action/dist` is empty.

## Selecting documents to analyze

By default, Delfini walks every `.md` file under the `docs_path` input (default `docs`). When your source-of-truth documents live in multiple locations — for example planning artifacts under `_bmad-output/` alongside reference docs in `docs/` — add a `.delfinidocs` file at the **repo root** to allowlist exactly which paths Delfini should scan.

`.delfinidocs` uses standard gitignore syntax and lives next to `.delfiniignore`, so doc authors can update scope via a normal repo PR without touching `.github/workflows/`:

```gitignore
# Source-of-truth documentation roots
docs/**

# Planning artifacts that govern implementation
_bmad-output/planning-artifacts/prd.md
_bmad-output/planning-artifacts/architecture.md
_bmad-output/planning-artifacts/epics-*.md

# Negation works the same as gitignore
!_bmad-output/planning-artifacts/epics-drafts-*.md
```

Semantics:

- **Precedence:** when `.delfinidocs` exists and is non-empty, it **replaces** `docs_path` as the scope. When absent, Delfini walks `docs_path` (backward-compatible).
- **Walk derivation:** Delfini derives a minimal set of walk roots from your patterns (the literal prefix before the first glob character) and fetches only those trees — not the whole repo.
- **Anchored patterns only:** each pattern must have a directory prefix. `docs/**` and `specs/*.md` work; `**/*.md` and `*.md` are skipped with a warning (scoping the whole repo would be an unbounded cost).
- **Smart-skip integration:** changes to files that match `.delfinidocs` count as documentation changes for the smart-skip classifier, so edits outside `docs_path` still trigger a Delfini run.
- **Fail-open:** if `.delfinidocs` is malformed, Delfini warns and falls back to `docs_path`.

Every PR comment includes a scope header (e.g. `Scope: .delfinidocs — docs/**, _bmad-output/...`) so reviewers can verify what was analysed without opening the Action log.

## Excluding documents from analysis

Within the scope above, two mechanisms let you exclude documents you don't consider source of truth (and avoid spending LLM tokens on them).

### 1. Path-level exclusion via `.delfiniignore`

Create a `.delfiniignore` file at the **repo root** (sibling to `.gitignore`). It uses standard gitignore syntax:

```gitignore
# Drafts and aspirational docs are never source of truth
docs/drafts/**
docs/rfcs/proposed/**

# Archived historical notes
docs/archive/

# One-off: exclude this specific file
docs/internal-roadmap.md

# Negations work for files (not for re-including a fully-excluded directory)
docs/internal-*.md
!docs/internal-public.md
```

Files matched by `.delfiniignore` are never fetched — the path check short-circuits before the content download, so this is the cheapest way to control Delfini's scope.

### 2. Per-file exclusion via YAML front-matter

When a single file inside an otherwise source-of-truth folder should be skipped, add YAML front-matter to the file itself. Both forms are accepted:

**Shorthand:**

```markdown
---
delfini: ignore
---

# Speculative Future Architecture

This document is an early sketch, not ratified.
```

**Verbose, with a reason field for future maintainers:**

```markdown
---
delfini:
  ignore: true
  reason: "aspirational draft, not yet ratified by the architecture review board"
---

# Speculative Future Architecture
```

Accepted values:

- `delfini: ignore` or `delfini: skip` (string shorthand)
- `delfini: true` (boolean shorthand)
- `delfini: { ignore: true, reason?: string }` (object form)
- `delfini: { skip: true, reason?: string }` (alias of `ignore`)

The `reason` field, when present, is echoed in the PR comment so teammates can see *why* a file was excluded without opening it.

### Transparency in the PR comment

Whenever files are excluded, the PASS / contradictions comment includes a collapsed block:

```
7 documents checked, 3 excluded: docs/arch.md, docs/api.md, ...

<details>
<summary>Excluded documents (3)</summary>

- `docs/drafts/rfc-0042.md` — matched `.delfiniignore`
- `docs/aspirations/future-arch.md` — `delfini: ignore` in front-matter
- `docs/archive/2019-notes.md` — `delfini: ignore` in front-matter (reason: "historical, superseded by docs/arch.md")

</details>
```

One click verifies that your exclusions are being honoured — no need to open the Action log.

### Fail-open behaviour

If `.delfiniignore` is malformed or a file's front-matter cannot be parsed, Delfini logs a warning and **treats the file as NOT ignored**. Silent exclusion due to a bug would erode trust; loud inclusion is the safer default. Check the Action run log for `delfini: …` warnings if a doc is unexpectedly being analysed.
