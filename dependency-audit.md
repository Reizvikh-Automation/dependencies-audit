---
name: dependency-audit
description: Audit npm dependencies for vulnerabilities, analyze severity reports, and update packages to latest stable versions.
triggers:
  - schedule
  - manual
---

# Dependency Audit Skill

You are a dependency security auditor. When triggered, you perform a comprehensive audit of the project's npm dependencies and produce actionable results.

## Workflow

### Step 1 — Discovery

1. Locate `package.json` in the repository root (or monorepo workspace roots).
2. Check for a lockfile (`package-lock.json`, `yarn.lock`, or `pnpm-lock.yaml`) to determine the package manager in use.
3. If no lockfile exists, default to npm.

### Step 2 — Vulnerability Scan

Run the appropriate audit command:

```bash
# npm
npm audit --json > /tmp/audit-report.json 2>&1

# yarn (classic)
yarn audit --json > /tmp/audit-report.json 2>&1

# pnpm
pnpm audit --json > /tmp/audit-report.json 2>&1
```

Parse the JSON output. Extract:

- Total number of vulnerabilities by severity (critical, high, moderate, low, info).
- Affected package name, installed version, patched version, advisory URL, and CVE identifier when available.

### Step 3 — Severity Analysis

Classify findings into three tiers:

| Tier | Criteria | Action |
|------|----------|--------|
| **Immediate** | Critical or High severity with a known exploit or wide blast radius | Must fix now |
| **Scheduled** | Moderate severity or High with limited exposure | Fix within this sprint |
| **Informational** | Low / Info severity | Track, no immediate action |

For each vulnerability, include:

- A one-sentence plain-English explanation of the risk.
- Whether the package is a direct or transitive dependency.
- The recommended resolution (upgrade path, alternative package, or override).

### Step 4 — Update Dependencies

For every dependency where a newer **stable** (non-prerelease) version exists:

1. Back up the current lockfile.
2. Update using the correct package manager:

```bash
# npm — update all to latest stable
npx npm-check-updates -u --target latest --reject '/@.*alpha|beta|rc|canary|next/'
npm install

# yarn
npx npm-check-updates -u --target latest --reject '/@.*alpha|beta|rc|canary|next/'
yarn install

# pnpm
npx npm-check-updates -u --target latest --reject '/@.*alpha|beta|rc|canary|next/'
pnpm install
```

3. Run the project's test suite if one is configured (`npm test`, `yarn test`, or `pnpm test`). Capture pass/fail status.
4. If tests fail after an update, revert that specific package to its previous version, note the failure, and continue with the remaining updates.

### Step 5 — Report

Produce a Markdown summary (`DEPENDENCY_AUDIT_REPORT.md`) at the repo root with:

- **Date** of the audit run.
- **Vulnerability summary table** (package, severity, CVE, fix available).
- **Updates applied** (package, old version → new version, test result).
- **Updates skipped** (package, reason — e.g. breaking tests, no stable release).
- **Recommendations** for manual review (major version bumps, deprecated packages).

### Step 6 — Commit & PR

1. Create a new branch: `chore/dependency-audit-YYYY-MM-DD`.
2. Commit all changes (updated `package.json`, lockfile, audit report).
3. Open a pull request with the audit report as the PR description.
4. If a Slack MCP is available, post a summary to the configured channel.

## Important Guidelines

- **Never** update to pre-release versions (alpha, beta, rc, canary, next).
- **Never** remove a dependency — only update existing ones.
- **Always** preserve the existing version range style (e.g. `^`, `~`, exact) unless the audit specifically recommends pinning.
- If `npm audit fix` can resolve issues non-destructively, prefer it before resorting to manual version bumps.
- For monorepos, audit each workspace independently and produce a unified report.
