# workflows — reusable CI workflows

Reusable GitHub Actions workflows shared across my repos. Today it hosts one:
**advisory Codex PR review.**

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

## Files

| File | Purpose |
| --- | --- |
| `.github/workflows/codex-review.yml` | The reusable workflow (`on: workflow_call`). |
| `examples/caller-codex-review.yml` | Drop-in caller template for adopting repos. |
| `examples/codex-review-prompt.md` | Starter rubric template (the only per-repo file). |
