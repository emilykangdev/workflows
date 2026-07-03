<!--
  THIS IS THE ONLY FILE YOU EDIT PER REPO.

  Copy it to `.github/codex-docs-sync-prompt.md` in your repo and rewrite it for
  that project. It is plain English instructions for the docs-sync agent —
  NOTHING ELSE:
    - No YAML, no GitHub Actions syntax, no `${{ ... }}` expressions.
    - Do not restate the general rules; the workflow prepends a fixed preamble
      that already tells the agent to treat code as source of truth, edit only
      markdown under the docs folder, ground every change in a real symbol, and
      flag ambiguous/destructive fixes instead of guessing.
  Everything below this comment is appended verbatim to that preamble.
-->

Point the docs-sync agent at THIS repo's documentation reality:

- **What's authoritative vs scratch.** Which folders under docs/ describe the
  live system (sync these) and which are archive/scratch/notes to leave alone.

- **Intent vs description.** Call out anything that is deliberately aspirational —
  a roadmap, a "planned" section, architecture decision records (ADRs) that record
  a past decision at a point in time. NEVER rewrite intent to match current code;
  flag a mismatch under "Needs human decision" instead.

- **Exact names.** Tell the agent to use this repo's real symbol/file/module names
  from the code, not English paraphrases — greppable names, not vibes.

- **Conventions.** The repo's doc structure, terminology, and voice to preserve.

Example (delete and replace):

  Sync only files under docs/. Treat docs/adr/ as historical — never rewrite a
  past ADR to match current code. The public API reference lives in
  docs/api/*.md and MUST match the exported signatures in src/api/; correct any
  drift there first. docs/roadmap.md is intent — leave it. Use exact exported
  names from src/. If a documented endpoint no longer exists in the code, do not
  delete the section silently — flag it under "Needs human decision".
