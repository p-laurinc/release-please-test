# gaia-release-please-test
test

Test harness for the Release Please + Helm OCI publishing pipeline planned for
[dnanexus/gaia](https://github.com/dnanexus/gaia). Faithful to the production
design but small enough to iterate on in minutes.

## What's in here

| Path | Purpose |
|---|---|
| `chart/` | Umbrella chart (analogue of `gaia/chart/`) |
| `components/hello/` | Subchart with a Dockerfile — produces an image that gets retagged |
| `components/chart-only/` | Subchart with no Dockerfile (analogue of `query-cache`/`alloy`) |
| `release-please-config.json` | Bumps every Chart.yaml + values.yaml on each release |
| `.release-please-manifest.json` | Seed version (`0.1.0`) |
| `.github/workflows/tests_e2e.yaml` | Stub: builds + pushes `:sha` image for `hello` |
| `.github/workflows/release-please-pr.yaml` | Opens/updates the Release PR on push to main |
| `.github/workflows/release-please-publish.yaml` | Fires after `tests_e2e` via `workflow_run`; retags image + publishes chart |

## Setup

```bash
# 1. Create the empty repo on GitHub (don't initialize it)
gh repo create gaia-release-please-test --public --confirm

# 2. Push this directory
cd /Users/plaurinc@dnanexus.com/dna/gaia-release-please-test
git init -b main
git add -A
git commit -m "feat: bootstrap release-please test harness"
git remote add origin https://github.com/<your-user>/gaia-release-please-test.git
git push -u origin main
```

After the push:

1. The initial push triggers `tests_e2e.yaml` (builds + pushes the `hello` image).
2. It also triggers `release-please-pr.yaml` — **but** because `bootstrap-sha` is
   not set, Release Please scans from the very first commit and may produce a
   noisy first PR. That's fine for testing; just delete it and the test below
   gives you a clean second run.

## Test scenarios

### 1. PR creation (happy path)

Push a `feat:` commit:

```bash
echo "trigger" >> README.md
git commit -am "feat: add greeting"
git push
```

Expected: within ~30 seconds, a Release PR titled
`chore(main): release 0.2.0` opens with these file changes:
- `chart/Chart.yaml`: `version: 0.2.0`, `appVersion: 0.2.0`
- `chart/values.yaml`: `global.gaia.version: 0.2.0`
- `components/hello/chart/Chart.yaml`: `version: 0.2.0`, `appVersion: 0.2.0`
- `components/chart-only/chart/Chart.yaml`: `version: 0.2.0`, `appVersion: 0.2.0`

### 2. Full publish chain

Merge the Release PR. Watch the Actions tab:

1. `release-please-pr.yaml` runs on the merge → tag `v0.2.0` + GitHub Release created
2. `tests_e2e.yaml` runs on the merge → builds + pushes `hello:<sha>`
3. After `tests_e2e` succeeds, `release-please-publish.yaml` fires via `workflow_run`:
   - `detect-release` finds `v0.2.0` at HEAD → `is_release=true`
   - `retag-images` does `imagetools create hello:<sha> --tag hello:0.2.0`
   - `publish-chart` packages + pushes `oci://ghcr.io/<user>/gaia-release-please-test/charts/gaia:0.2.0`

Verify artifacts:

```bash
docker manifest inspect ghcr.io/<user>/gaia-release-please-test/hello:0.2.0
helm pull oci://ghcr.io/<user>/gaia-release-please-test/charts/gaia --version 0.2.0
tar xzf gaia-0.2.0.tgz -O gaia/values.yaml | grep -A1 'gaia:'
# → should show: version: 0.2.0
```

### 3. Non-release commits short-circuit

Push a `chore:` commit (not a releasable type):

```bash
echo "x" >> README.md && git commit -am "chore: no-op" && git push
```

Expected:
- `release-please-pr.yaml` runs, does nothing visible (no new Release PR; if a
  Release PR is already open, the chore commit doesn't add anything to it).
- `tests_e2e.yaml` runs, builds + pushes `:sha` (this is fine).
- `release-please-publish.yaml` runs `detect-release`, finds no `v*` tag at HEAD,
  `is_release=false`, downstream jobs skipped.

### 4. Failure path (e2e breaks)

Edit `components/hello/Dockerfile` to introduce a build failure, then push a
`feat:` commit, merge the Release PR. Observe:
- Tag + GitHub Release are still created (correct — `release-please-pr.yaml`
  doesn't depend on e2e).
- `tests_e2e.yaml` fails.
- `release-please-publish.yaml` does NOT run (the `conclusion == 'success'`
  filter on the `workflow_run` trigger gates it).

### 5. Cleanup

```bash
# Delete tags
git tag -d v0.2.0 && git push origin :refs/tags/v0.2.0
# Delete the Release on GitHub
gh release delete v0.2.0 --yes
# Delete published packages from GHCR (UI or gh api)
```

## What this does NOT cover

- Branch-protection interaction (no rules set up here)
- Interaction with the real Gaia repo's composite actions
  (`./.github/actions/get-projects-matrix`) — production reuses them; here we
  hardcode the matrix
- ARM runners (production uses `ubuntu-24.04-arm`; here we use `ubuntu-latest`)
- The `bootstrap-sha` workflow — production sets it via a follow-up PR after
  merge; here we just accept the first noisy PR
# release-please-test
