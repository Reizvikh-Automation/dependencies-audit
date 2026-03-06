# Dependency Audit Automation

A Cursor plugin that automatically audits your npm dependencies for vulnerabilities every week, updates packages to the latest stable versions, and opens a pull request with a detailed report.

## What it does

Every Monday at 9:00 AM UTC (configurable), a cloud agent:

1. **Scans** your `package.json` for known vulnerabilities using `npm audit`
2. **Classifies** findings by severity — Critical/High (immediate), Moderate (scheduled), Low/Info (track)
3. **Updates** all dependencies to the latest stable version, skipping pre-releases
4. **Runs your tests** to validate updates — reverts any package that breaks the build
5. **Generates a report** (`DEPENDENCY_AUDIT_REPORT.md`) with full details
6. **Opens a PR** on a `chore/dependency-audit-YYYY-MM-DD` branch
7. **Notifies your team** via Slack (if Slack MCP is connected)

## Components

| Type | Name | Purpose |
|------|------|---------|
| **Agent** | `dependency-auditor` | Weekly scheduled agent that orchestrates the full audit cycle |
| **Skill** | `dependency-audit` | Step-by-step instructions for scanning, analyzing, updating, and reporting |
| **Rule** | `dependency-management` | Enforces safe update practices when modifying package.json |
| **Command** | `/audit-dependencies` | Manually trigger an audit anytime from the Cursor editor |

## Installation

Install from the [Cursor Marketplace](https://cursor.com/marketplace):

1. Open Cursor
2. Type `/add-plugin dependency-audit-automation`
3. Or browse to [cursor.com/marketplace](https://cursor.com/marketplace) and click **Install**

## Setting up the weekly automation

After installing the plugin, create the automation in Cursor:

1. Go to [cursor.com/automations/new](https://cursor.com/automations/new)
2. Set the **trigger** to **Schedule** → `Every Monday at 9:00 AM` (or customize with cron: `0 9 * * 1`)
3. Set the **prompt** to: `Run the dependency-auditor agent to audit and update all npm dependencies`
4. Enable **GitHub** integration so the agent can create branches and PRs
5. (Optional) Enable **Slack** MCP to receive notifications
6. Save and activate

## Manual usage

Trigger an audit anytime from the Cursor editor:

```
/audit-dependencies
```

## Supported package managers

- **npm** (detected via `package-lock.json`)
- **Yarn Classic** (detected via `yarn.lock`)
- **pnpm** (detected via `pnpm-lock.yaml`)

## Configuration

The automation uses sensible defaults. To customize:

- **Schedule**: Edit the cron expression in the automation settings at cursor.com/automations
- **Skip packages**: Add packages to the reject pattern in the skill
- **Severity threshold**: Modify the tier classification in the skill to match your team's risk tolerance

## Example audit report

```markdown
# Dependency Audit Report — 2026-03-06

## Vulnerability Summary

| Package | Severity | CVE | Installed | Fixed | Type |
|---------|----------|-----|-----------|-------|------|
| lodash  | High     | CVE-2021-23337 | 4.17.20 | 4.17.21 | direct |
| axios   | Moderate | CVE-2023-45857 | 1.5.0   | 1.6.0   | direct |

## Updates Applied

| Package | Old Version | New Version | Tests |
|---------|-------------|-------------|-------|
| lodash  | 4.17.20     | 4.17.21     | ✅ Pass |
| react   | 18.2.0      | 18.3.1      | ✅ Pass |
| axios   | 1.5.0       | 1.7.9       | ✅ Pass |

## Updates Skipped

| Package | Reason |
|---------|--------|
| webpack | Major version bump (5 → 6) — manual review recommended |

## Recommendations

- Review webpack 6 migration guide before upgrading
- Consider replacing `moment` with `dayjs` (moment is in maintenance mode)
```

## License

MIT
