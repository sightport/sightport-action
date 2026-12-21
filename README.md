# Sightport GitHub Action

Runs [`sightport lint`](https://sightport.dev) in CI. It checks the instruction and config files your AI coding agents read (CLAUDE.md, AGENTS.md, `.claude/rules`, Copilot instructions, Claude settings, hooks and MCP config, and more) and reports the ones an agent will silently ignore or load differently from what you expect.

Findings show up as annotations on the pull request diff, and optionally in GitHub code scanning (SARIF).

## Usage

```yaml
# .github/workflows/sightport.yml
name: Sightport
on: [pull_request]
permissions:
  contents: read
  security-events: write   # only needed for the SARIF upload
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: sightport/sightport-action@v1
        with:
          sarif-file: sightport.sarif   # optional
      - uses: github/codeql-action/upload-sarif@v4   # optional: Security > Code scanning
        if: always()
        with:
          sarif_file: sightport.sarif
          category: sightport
```

The SARIF upload works on public repositories. On a private repository, code scanning needs [GitHub Code Security](https://docs.github.com/en/code-security) enabled (otherwise `upload-sarif` fails with "Advanced Security must be enabled"), and the job also needs `actions: read`. Without it, leave out `sarif-file` and the upload step: the annotations on the diff still work.

## Pull-request check (Sightport Team)

With `pr-check: true`, the action also compares what each agent loads before and after the pull request and posts it as one comment, which it updates on every push. The comment lists files each agent gains, loses or loads differently, how close Codex gets to its 32 KiB `AGENTS.md` budget, new lint findings with fix hints, and agent config the PR adds: hooks, MCP servers, API base-URL overrides, permission bypasses and hidden Unicode characters. It runs `sightport diff` and needs Node.js 22 or later.

```yaml
name: Sightport
on: [pull_request]
permissions:
  contents: read
  pull-requests: write   # to post the comment
jobs:
  sightport:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: sightport/sightport-action@v1
        with:
          pr-check: true
          license-key: ${{ secrets.SIGHTPORT_LICENSE }}
          pr-check-fail-on: error   # optional: fail on high-risk config or lost instructions
```

The full comment needs a Sightport Team licence key. Without one, the comment is a one-line summary of what changed. Pull requests from forks get no secrets and a read-only token, so they get the summary in the job summary only. The check is always written to the job summary, and the Markdown file is the `pr-check-file` output.

## Inputs

| Input | Default | |
|---|---|---|
| `path` | `.` | Folder the agents are started from. For monorepos where people start agents in subfolders, run the action once per folder. |
| `agents` | from `.sightport.json`, else all | `claude, codex, copilot, gemini, antigravity, cursor` or exact agent ids |
| `fail-on` | from `.sightport.json`, else `error` | `error`, `warning`, `info`, `none` |
| `sarif-file` | (none) | Also write SARIF to this file |
| `version` | `latest` | `@sightport/cli` version to run. Pin it for reproducible builds. |
| `pr-check` | `false` | On pull requests, post the agent context check as a comment |
| `license-key` | (none) | Sightport licence key for the full PR check, from a secret |
| `pr-check-fail-on` | `none` | Fail the job on a PR check change this severe or worse (`error`, `warning`, `info`). Needs a key |
| `github-token` | `github.token` | Token used to post the comment |

User-level files (`~/.claude` and similar) are always ignored in CI. Choose agents and suppress rules with a `.sightport.json` at the repository root; see the [docs](https://sightport.dev/docs).

## How it works

The action is a small shell wrapper. It runs `npx @sightport/cli` (needs Node.js 22 or later, which GitHub-hosted runners have; on a self-hosted runner, add `actions/setup-node` first), so the Sightport CLI itself is downloaded from npm at run time. The CLI is free to use but not open source; see its licence on npm.
