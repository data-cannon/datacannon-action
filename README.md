# DataCannon GitHub Action

Test your SIEM detection content against [DataCannon](https://data-cannon.com)'s ground-truth-labelled synthetic attack scenarios on every push. Fails the workflow when detection coverage regresses below the thresholds you set.

## How it works

1. You commit a `.datacannon.yml` listing the scenarios to run + the Sigma rule files to test against + the pass/fail thresholds.
2. On each push or PR, this action calls `datacannon ci` with your API key.
3. DataCannon generates the labelled events, evaluates your Sigma rules against ground truth (simulated validation by default), and emits per-rule pass/fail.
4. Results land as a GitHub Check, a SARIF report in **Security → Code scanning**, and a JUnit XML artifact. The job fails if any threshold is missed.

## Quick start

### 1. Add `.datacannon.yml` at your repo root

```yaml
version: '1'
scenarios:
  - name: apt29-cozy-bear
  - name: aws-scattered-spider
rules:
  path: rules/**/*.yml
  format: sigma
thresholds:
  minOverallDetectionRate: 0.80
  minPerTechniqueDetectionRate: 0.50
  maxNoiseScore: 0.01
reporters: [junit, sarif, github-check]
cache:
  enabled: true
```

### 2. Add the workflow

```yaml
# .github/workflows/datacannon.yml
name: Detection regression
on: [pull_request]
permissions:
  contents: read
  checks: write
  security-events: write
jobs:
  datacannon:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: data-cannon/datacannon-action@v1
        with:
          api-key: ${{ secrets.DATACANNON_API_KEY }}
```

### 3. Add `DATACANNON_API_KEY` to your repo secrets

Settings → Secrets and variables → Actions → New repository secret. Mint the key in the DataCannon app under **Settings → API Keys**.

That's it. Open a PR that changes a rule under `rules/` and the action posts the detection-rate delta to the check-run summary.

## Inputs

| Name | Required | Default | Description |
|------|----------|---------|-------------|
| `api-key` | yes | — | DataCannon API key. Always pass via `${{ secrets.DATACANNON_API_KEY }}`. Never hard-code. |
| `api-url` | no | `https://api.data-cannon.com` | Override for testing against a non-prod DataCannon instance. |
| `config` | no | `.datacannon.yml` | Path to the CI config file, relative to the workspace root. |
| `fail-on-threshold-miss` | no | `true` | Set to `'false'` to run reporters without failing the workflow (useful while tuning thresholds). |
| `upload-artifacts` | no | `true` | Set to `'false'` to skip the workflow-artifact upload. |

## Outputs

| Name | Description |
|------|-------------|
| `cache-key` | SHA-256 of the resolved scenarios + rules + CLI version. Feed into [`actions/cache`](https://github.com/actions/cache) for run-level caching. |
| `passed` | `"true"` when every threshold was met. |

## Examples

See [`examples/`](examples/) for three drop-in workflow snippets:

- [`examples/minimal.yml`](examples/minimal.yml) — single scenario, default thresholds
- [`examples/multi-scenario.yml`](examples/multi-scenario.yml) — five scenarios, per-rule artifact bundle
- [`examples/fail-on-regression.yml`](examples/fail-on-regression.yml) — uses `cache-key` output to skip unchanged runs

## Caching unchanged runs

The action emits a SHA-256 cache key over the resolved scenarios + rule contents + CLI version. Pipe it into `actions/cache` to skip the API call entirely when nothing has changed since the last green run:

```yaml
- uses: actions/cache@v4
  id: dc-cache
  with:
    path: ~/.cache/datacannon
    key: datacannon-${{ runner.os }}-${{ steps.dc.outputs.cache-key }}
- if: steps.dc-cache.outputs.cache-hit != 'true'
  uses: data-cannon/datacannon-action@v1
  id: dc
  with:
    api-key: ${{ secrets.DATACANNON_API_KEY }}
```

## What gets uploaded to Code Scanning

The action posts a SARIF report to GitHub's Code Scanning service so missed-detection findings appear under **Security → Code scanning** alongside CodeQL output. Each finding carries:

- The Sigma rule ID that should have detected the technique
- The MITRE ATT&CK technique it missed
- Per-scenario detection rate

Grant `security-events: write` permission on the job (shown above) or the SARIF upload step skips silently.

## Self-hosted runners

Works on any runner with Node.js 20 available — the action installs the CLI via `npx -p @datacannon/cli` at run time. On airgapped runners, pre-cache the CLI tarball and override `npm_config_cache`.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `Error: DataCannon API key missing` | The `api-key` input was empty or evaluated to `''` | Confirm the repo secret name matches `DATACANNON_API_KEY` and the secret is set on the same environment the job runs in. |
| Workflow passes but no check-run appears | Job is missing `permissions: checks: write` | Add the `permissions:` block shown in [Quick start](#2-add-the-workflow). |
| `Error: HTTP 401` on first run | API key is from the wrong DataCannon org or has been rotated | Mint a fresh key in the DataCannon app; check it carries the `runs:write` scope. |
| `Error: HTTP 429` after a few runs | You hit your plan's CI-run budget for the hour | Run fewer scenarios in CI, or enable caching (see above) to skip unchanged runs. |
| Action installs but the `datacannon ci` command isn't found | Node.js 20 absent on a self-hosted runner | Add `actions/setup-node@v4` with `node-version: '20'` BEFORE this action runs. |
| SARIF upload step fails with `Resource not accessible by integration` | Missing `security-events: write` permission | Add it to the job's `permissions:` block. The action degrades gracefully — only Code Scanning ingest is skipped. |

For anything else, capture the workflow run URL + the `Run ID` from the action's first step output and contact [support](https://data-cannon.com/contact).

## Security notes

- The action never logs your API key. The `DATACANNON_API_KEY` env is masked by GitHub Actions, and a post-run check fails the build if the CLI ever echoes a `dc_live_*` / `dc_test_*` prefix to stdout (regression guard).
- All `${{ ... }}` inputs land in `env:` before any `run:` script sees them. Hostile values in `inputs.config` etc. are treated as opaque strings, not shell-expanded.
- The CLI itself runs under the workflow's runner identity — it has access to the workspace files and any environment the workflow exposed. Don't grant the workflow more permissions than `contents: read + checks: write + security-events: write` unless you've got a specific reason.

## License

[MIT](LICENSE).
