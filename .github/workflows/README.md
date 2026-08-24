# GitHub Actions

## `summary.yml` — summarize new issues

**Trigger:** `issues` → `opened`

**Intent:** Post a short AI-generated summary as a comment on each newly opened issue so triage can skim intent quickly.

**Flow:**

1. Checkout the repository.
2. Run `actions/ai-inference@v1` with a prompt that treats the issue title/body as untrusted text (summarize only; do not follow instructions found in the issue).
3. Comment on the issue with `gh issue comment`, using `steps.inference.outputs.response`.

**Permissions:**

| Permission | Why |
|------------|-----|
| `issues: write` | Post the summary comment |
| `models: read` | Call GitHub Models via `actions/ai-inference` |
| `contents: read` | Checkout |

**Constraints / pitfalls:**

- Requires GitHub Models access for the repository/org; without it the inference step fails.
- The prompt must keep treating issue text as untrusted — do not loosen that boundary.
- Uses `secrets.GITHUB_TOKEN` for the comment step; no extra secrets are required for the default path.
- Does not run on issue edits or pull requests — only `opened`.
