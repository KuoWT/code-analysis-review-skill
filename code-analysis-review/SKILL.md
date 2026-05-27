---
name: code-analysis-review
description: Use this skill when asked to analyze C# or Python code, a repository, a pull request, a diff, or selected files for static code issues, security vulnerabilities, performance risks, algorithmic complexity, maintainability, and test gaps. Use it when the user wants a code review, risk report, README-style project Markdown analysis, OWASP/CWE mapping, or tool-assisted local analysis recommendations.
---

# Code Analysis Review

## Overview

Use this skill to perform structured C# and Python code analysis across three tracks: static correctness, security, and performance/complexity. Favor evidence from the codebase, precise locations, practical fixes, and a project-level Markdown report when requested.

## Scope

Primary languages:

- C#: .NET, ASP.NET Core, Entity Framework, LINQ, async/await, dependency injection, configuration, NuGet.
- Python: scripts, packages, web apps, CLIs, data processing, async code, dependency files, virtual environments.

Analyze only what is available locally unless the user explicitly provides or asks to fetch external context. If a repository includes other languages, mention relevant cross-language findings only when they affect C# or Python behavior.

## Workflow

1. Establish target scope: entire repository, PR/diff, selected files, or pasted code.
2. Inspect structure with fast local searches. Prefer `rg`, `rg --files`, and language-native project files such as `.csproj`, `.sln`, `pyproject.toml`, `requirements.txt`, `Pipfile`, `poetry.lock`, and `packages.lock.json`.
3. Identify entry points, trust boundaries, data flows, persistence layers, external calls, auth paths, background jobs, and hot paths.
4. Analyze findings in three passes:
   - Static code analysis: correctness, null handling, exceptions, lifecycle, concurrency, maintainability, API misuse, test gaps.
   - Security vulnerabilities: injection, auth/authz, secrets, unsafe deserialization, SSRF, path traversal, XSS, CSRF, cryptography, dependency risk, sensitive data exposure.
   - Performance and complexity: Big-O, N+1 queries, excessive allocations, blocking I/O, unbounded loops, repeated work, inefficient LINQ/comprehensions, missing batching or streaming.
5. Use local tools when they are already available or easy to run without disrupting the project. Do not install new tools unless the user asks or approves.
6. Report only findings that are demonstrable or strongly supported. Avoid generic lint advice unless it creates real risk.
7. If the user asks for implementation, make focused fixes after the analysis and verify them.

## Language Checks

For C#, pay special attention to:

- Nullable reference type warnings, null-forgiving misuse, unchecked casts, exception swallowing.
- ASP.NET model binding, authorization attributes, middleware order, CORS, antiforgery, logging of sensitive values.
- Entity Framework query shape, lazy loading, N+1 queries, client-side evaluation, missing cancellation tokens.
- Async deadlocks, `.Result`, `.Wait()`, fire-and-forget tasks, shared mutable state.
- Configuration sources, secrets in `appsettings*.json`, connection strings, JWT validation, cookie settings.

For Python, pay special attention to:

- Unsanitized input reaching `subprocess`, SQL, file paths, templates, YAML/pickle/deserialization, HTTP clients.
- Flask/FastAPI/Django auth, CSRF, CORS, debug mode, secret keys, dependency injection and request lifecycle.
- Broad `except`, mutable defaults, global state, import side effects, unsafe temp files, missing timeouts.
- Inefficient loops over dataframes/lists, eager materialization, unbounded reads, blocking calls in async functions.
- Dependency files and lockfiles for vulnerable or stale packages.

## Security Mapping

When a security issue is found, include OWASP and CWE mapping when reasonably clear:

- OWASP Top 10 category, such as A01 Broken Access Control or A03 Injection.
- CWE identifier, such as CWE-89 SQL Injection, CWE-22 Path Traversal, CWE-798 Hard-coded Credentials, CWE-502 Deserialization of Untrusted Data.

If the mapping is uncertain, say so briefly instead of forcing a label.

## Tool Guidance

Suggest and, when appropriate, run existing local tools:

- C#: `dotnet build`, `dotnet test`, `dotnet format`, Roslyn analyzers, SecurityCodeScan, `dotnet list package --vulnerable`, `dotnet list package --outdated`.
- Python: `python -m compileall`, `pytest`, `ruff`, `mypy`, `bandit`, `pip-audit`, `safety`, `semgrep`.
- Cross-language: `semgrep`, `trivy fs`, `gitleaks`, `detect-secrets`.

If a tool is missing, report it as a recommendation rather than blocking the review.

## Output

Lead with findings ordered by severity. Each finding should include severity, category, location, evidence, impact, recommendation, and test suggestion.

Severity guidance:

- Critical: likely exploitable remote compromise, credential leakage, privilege escalation, or data loss.
- High: exploitable security flaw, common production outage path, or severe correctness bug.
- Medium: realistic bug, performance issue under expected load, missing validation, or maintainability risk with clear impact.
- Low: minor risk, hardening, clarity, or test coverage improvement.

For project-level Markdown reports or README-style output, read `references/report-template.md` and follow its structure.
