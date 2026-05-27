# README-Style Project Analysis Report

Use this template when the user asks for a project Markdown report, `README.md`-style analysis, repository assessment, or deliverable file. Keep the report useful as a project entry point: clear purpose first, then actionable risk analysis.

```markdown
# <Project Name> Code Analysis Report

## Overview

Briefly describe the project, detected stack, main entry points, and analysis scope.

## Technology Stack

| Area | Detected |
| --- | --- |
| Language | C# / Python |
| Framework | ASP.NET Core / FastAPI / Django / Flask / other |
| Runtime | .NET version / Python version |
| Package Files | `.csproj`, `.sln`, `pyproject.toml`, `requirements.txt`, etc. |
| Test Tools | xUnit, NUnit, pytest, unittest, etc. |

## Executive Summary

| Severity | Count |
| --- | ---: |
| Critical | 0 |
| High | 0 |
| Medium | 0 |
| Low | 0 |

Summarize the highest-priority risks in 3-6 bullets.

## Findings

### <Severity>: <Finding Title>

| Field | Detail |
| --- | --- |
| Category | Static Analysis / Security / Performance and Complexity |
| Location | `path/to/file.ext:line` |
| OWASP | Axx category, or N/A |
| CWE | CWE-xxx, or N/A |
| Confidence | High / Medium / Low |

**Evidence**

Explain the concrete code path, input, condition, or dependency that creates the issue.

**Impact**

Explain what can fail, leak, slow down, or be exploited.

**Recommendation**

Describe the smallest safe fix and any architectural follow-up.

**Test Suggestion**

Name the unit, integration, security, or performance test that would prove the fix.

## Static Code Analysis

Summarize correctness, maintainability, exception handling, null handling, type usage, and test coverage risks.

## Security Review

Summarize auth/authz, injection, secrets, deserialization, cryptography, dependency, logging, and data exposure risks.

## Performance and Complexity

Summarize hot paths, Big-O concerns, database query shape, I/O behavior, concurrency, memory pressure, and scalability limits.

## Tooling Results

| Tool | Status | Notes |
| --- | --- | --- |
| `dotnet build` / `pytest` | Run / Not run / Not available | Key result |
| `bandit` / `semgrep` / analyzer | Run / Not run / Not available | Key result |

## Recommended Priority

1. Fix Critical and High security vulnerabilities.
2. Fix correctness bugs that can corrupt data or break production flows.
3. Add tests around the changed or risky paths.
4. Address performance issues proven by expected data size or hot-path usage.
5. Clean up maintainability issues that slow future changes.

## Appendix

Include assumptions, skipped areas, commands run, and residual risks.
```

When writing this report to a file, prefer `README.md` only if the user explicitly asks to replace or create a project README. Otherwise use a safer name such as `CODE_ANALYSIS_REPORT.md`.
