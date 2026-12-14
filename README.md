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

## Inputs

| Input | Default | |
|---|---|---|
| `path` | `.` | Folder the agents are started from. For monorepos where people start agents in subfolders, run the action once per folder. |
| `agents` | from `.sightport.json`, else all | `claude, codex, copilot, gemini, antigravity, cursor` or exact agent ids |
| `fail-on` | from `.sightport.json`, else `error` | `error`, `warning`, `info`, `none` |
| `sarif-file` | (none) | Also write SARIF to this file |
| `version` | `latest` | `@sightport/cli` version to run. Pin it for reproducible builds. |

User-level files (`~/.claude` and similar) are always ignored in CI. Choose agents and suppress rules with a `.sightport.json` at the repository root; see the [docs](https://sightport.dev/docs).

## How it works

The action is a small shell wrapper. It runs `npx @sightport/cli` (needs Node.js 22 or later, which GitHub-hosted runners have; on a self-hosted runner, add `actions/setup-node` first), so the Sightport CLI itself is downloaded from npm at run time. The CLI is free to use but not open source; see its licence on npm.
