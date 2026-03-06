---
name: audit-dependencies
description: Manually trigger a full dependency audit — scans for vulnerabilities, updates packages to latest stable, and opens a PR.
---

Run the dependency-audit skill now. Perform a full vulnerability scan of all npm dependencies, update every package to the latest stable version (skip pre-releases), run the test suite to validate, generate DEPENDENCY_AUDIT_REPORT.md, and open a pull request with the results. If any update breaks tests, revert it and note the failure in the report.
