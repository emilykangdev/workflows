# workflows — reusable CI workflows

Reusable GitHub Actions workflows shared across my repos. Today it hosts two:
**advisory Codex PR review** (`codex-review.yml`) and **docs↔code sync**
(`docs-sync.yml`).

## What this is (and isn't)

`codex-review.yml` is a reusable workflow that runs an **OpenAI Codex** code review
on each pull request, keyed to a **per-repo rubric** file, and posts the result as a
single PR comment. It is **advisory**: it never blocks merge. It complements your
deterministic gates (tests, lint, type-check, security scanners) — it does not
replace them. Treat its output as a second opinion, not a required check.

Adopting it in a new repo is a ~10-line caller workflow plus one plain-text rubric
file. The review plumbing (checkout, prompt building, the security split, posting)
lives here once and is not duplicated per repo.

## How it works

```
caller repo (.github/workflows/codex-review.yml)
   on: pull_request  ──uses──▶  emilykangdev/workflows/.github/workflows/codex-review.yml@<sha>

   job: codex                         job: post_feedback   (needs: codex)
   permissions: contents: read        permissions: pull-requests: write
   - checkout PR merge ref            - github-script:
   - build prompt: preamble +           createComment(review)  ← only side effect
     <your rubric file>
   - run Codex (read-only sandbox)
   - output: review string  ──────────▶ (string only; never PR code)
```

The **two-job split is the security boundary**: the job that sees untrusted PR code
(`codex`) has read-only permission and cannot post anywhere; the job that can write
to the PR (`post_feedback`) never checks out or runs PR code — it only forwards a
string. PR code therefore can never execute with write access.

The prompt sent to Codex is a fixed preamble (PR number, repo, and the exact
`git log` / `git diff BASE...HEAD` commands scoped to this PR) followed by the
contents of your rubric file. **If the rubric file is missing, the workflow fails
loudly (`exit 1`)** rather than reviewing with no rubric and reporting success.

## Adopt in a new repo in 3 steps

From the root of the repo you want to add review to:

```bash
# 1. Add the caller workflow.
mkdir -p .github/workflows
curl -fsSL https://raw.githubusercontent.com/emilykangdev/workflows/main/examples/caller-codex-review.yml \
  -o .github/workflows/codex-review.yml
#    It ships pinned to a known-good commit SHA; re-pin to a newer one when you
#    want to adopt changes (see "Bumping the pinned SHA" below).

# 2. Add a rubric and rewrite it for this repo (plain instructions, no YAML).
curl -fsSL https://raw.githubusercontent.com/emilykangdev/workflows/main/examples/codex-review-prompt.md \
  -o .github/codex-review-prompt.md
$EDITOR .github/codex-review-prompt.md

# 3. Set the secret (smallest blast radius — see "Secrets" below).
gh secret set OPENAI_API_KEY        # paste your key when prompted

git add .github/ && git commit -m "Add advisory Codex PR review" && git push
```

Open a PR and you should get one advisory comment within a couple of minutes. The
rubric file is the only thing you tailor per repo.

> **Keep it advisory:** do **not** add the `Codex Review` check to your branch's
> required status checks. A workflow can't make itself non-blocking — "advisory"
> means you leave it out of branch-protection's required checks, so a red run (or a
> deliberately loud failure like a missing rubric) never blocks merge.

## Security notes

- **Trigger on `pull_request`, never `pull_request_target`.** `pull_request_target`
  runs with the base repo's secrets and write token against untrusted fork code —
  exactly what this design avoids.
- **Pass the secret explicitly**, `secrets: { OPENAI_API_KEY: ... }`, **not**
  `secrets: inherit`. `inherit` would hand this workflow *all* of the caller's
  secrets; we want only the one key.
- **Pin the `uses:` to a commit SHA**, never `@main`. A SHA means a change pushed
  here can't silently start running in every adopting repo — each repo upgrades
  deliberately.
- **Third-party actions are pinned to commit SHAs** inside the reusable workflow
  (`actions/checkout`, `openai/codex-action`, `actions/github-script`), each with a
  trailing `# vX.Y.Z` comment for readability.
- **Least privilege:** the `codex` job is `contents: read` only; `post_feedback` is
  `pull-requests: write` only. The caller's `permissions` block is the ceiling both
  jobs sit under.

### Secrets: two strategies

| Strategy | How | Blast radius | Use when |
| --- | --- | --- | --- |
| **(a) Per-repo secret** *(recommended for a handful of repos)* | `gh secret set OPENAI_API_KEY` in each repo | Smallest — one key per repo, rotate/revoke independently | You have a few repos and want isolation |
| **(b) Org secret scoped to selected repos** | Create an organization secret, scope it to the chosen repos, set/rotate once | One key shared across N repos — rotate in one place, but one leak affects all | You have many repos **and a GitHub org** |

**Tradeoff:** (a) is more keys to manage but isolates a leak to a single repo and
lets you rotate per repo; (b) is set-and-rotate-once but a single compromised key
exposes every scoped repo. Note **(b) requires a GitHub organization** — personal
accounts do not have org secrets, so on a personal account use (a).

## Bumping the pinned SHA across adopting repos

When this repo changes and you want adopters to pick it up, bump the SHA they pin
(nothing rolls out automatically — that's the point of pinning).

```bash
# Get the SHA to pin (latest on main of this repo):
gh api repos/emilykangdev/workflows/commits/main --jq '.sha'
```

Then in each adopting repo, update the one line in `.github/workflows/codex-review.yml`:

```yaml
    uses: emilykangdev/workflows/.github/workflows/codex-review.yml@<new-sha>
```

Commit and push. Review the diff between the old and new SHA first
(`gh api repos/emilykangdev/workflows/compare/<old>...<new>`) so you know what
you're adopting.

---

# docs-sync — automated docs↔code alignment

`docs-sync.yml` is a reusable workflow that reads the **whole repository**, compares
it against the markdown under a `docs/` folder, and **fixes any document that has
drifted from the code** — wrong paths, stale signatures, architecture statements the
code no longer matches, removed features, outdated versions. It opens the result as a
**draft pull request** at the scale of a full `update-docs` pass. Code is the source
of truth; docs lag; this closes the gap on a cadence instead of by hand.

Adoption is the same shape as codex-review: a ~15-line caller plus one plain-text
rubric file, reusing the same `OPENAI_API_KEY` secret.

## How it works

```
caller repo (.github/workflows/docs-sync.yml)
   on: workflow_dispatch / schedule  ──uses──▶  emilykangdev/workflows/.github/workflows/docs-sync.yml@<sha>

   job: docs_sync   (permissions: contents: write, pull-requests: write)
   - checkout full repo (default branch)
   - build prompt: update-docs preamble + <your rubric file>
   - run Codex (workspace-write): edits ONLY markdown under docs-path
   - stage docs-path only → if drift: branch + commit + push
   - gh pr create --draft   ← the human review gate
```

The prompt is a fixed preamble (code is source of truth; edit only markdown under
`docs-path`; ground every change in a real symbol; flag ambiguous/destructive fixes
under "Needs human decision"; never rewrite intent/roadmaps/ADRs to match code)
followed by your per-repo rubric. **If the rubric or the docs folder is missing, the
workflow fails loudly (`exit 1`)** rather than syncing against nothing.

## Security — this one has write access (codex-review does not)

codex-review is read-only and runs over untrusted PR code. **docs-sync runs an AI
agent with write access** (it edits docs, pushes a branch, opens a PR), so its safety
model is different:

- **Trusted triggers ONLY.** Call it from `workflow_dispatch`, `schedule`, or `push`
  to a protected branch. **NEVER** `pull_request` / `pull_request_target` — that would
  give an agent write access while acting on attacker-controlled fork input.
- **The draft PR is the gate.** Nothing merges automatically; every change is a draft
  a human reviews. The workflow never touches required status checks or protected
  branches directly.
- **Docs-only, defense in depth.** Even though the agent is told to edit only markdown
  under `docs-path`, the job stages **only** that path before committing — so source
  code can never be committed by this workflow even if the agent strays.
- Same secret hygiene as codex-review: pass `OPENAI_API_KEY` explicitly (never
  `secrets: inherit`), pin the `uses:` to a commit SHA, third-party actions pinned.

## Adopt in a new repo

```bash
mkdir -p .github/workflows
curl -fsSL https://raw.githubusercontent.com/emilykangdev/workflows/main/examples/caller-docs-sync.yml \
  -o .github/workflows/docs-sync.yml          # then set the pinned SHA (see "Bumping" above)
curl -fsSL https://raw.githubusercontent.com/emilykangdev/workflows/main/examples/codex-docs-sync-prompt.md \
  -o .github/codex-docs-sync-prompt.md
$EDITOR .github/codex-docs-sync-prompt.md     # point it at THIS repo's docs reality
gh secret set OPENAI_API_KEY                  # reuse the same key as codex-review
git add .github/ && git commit -m "Add automated docs sync" && git push
```

Then run it from the repo's **Actions** tab (`Docs Sync` → *Run workflow*), or wait
for the weekly schedule. A draft PR appears only if something actually drifted.

## Files

| File | Purpose |
| --- | --- |
| `.github/workflows/codex-review.yml` | Advisory PR-review reusable workflow (`on: workflow_call`). |
| `examples/caller-codex-review.yml` | Drop-in caller template for PR review. |
| `examples/codex-review-prompt.md` | Starter review rubric (per-repo file). |
| `.github/workflows/docs-sync.yml` | Docs↔code sync reusable workflow (`on: workflow_call`). |
| `examples/caller-docs-sync.yml` | Drop-in caller template for docs sync. |
| `examples/codex-docs-sync-prompt.md` | Starter docs-sync rubric (per-repo file). |
