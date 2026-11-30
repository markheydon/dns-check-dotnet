# Agent Instructions

Repository-specific operating rules for AI coding agents.

## Core Context

Read before non-trivial changes:

- `GOALS.md`
- `SCOPE.md`
- `CONVENTIONS.md`
- `plan/MONITORING_API_REFERENCE.md` - monitoring API maintainer reference
- `adr/` - accepted decisions (read-only monitoring scope; typed HTTP client and DI)

## Language

UK English in documentation, comments, and user-facing text. Do not use the em dash (U+2014); see `CONVENTIONS.md` (Documentation).

## Tech Stack

- Library targets **.NET 8.0 and .NET 10.0** (`TargetFrameworks` on the client project; samples focus on 10).
- xUnit v3 with Microsoft.Testing.Platform; NSubstitute when mocks are required; built-in asserts only (see `CONVENTIONS.md` - Testing).
- API client only (no database).
- Register with `AddDnsCheckClient` and `IHttpClientFactory` per [ADR-0002](adr/adr-0002-typed-http-client-and-di.md).
- GET-only v1 monitoring API per [ADR-0001](adr/adr-0001-read-only-monitoring-sdk.md).

## Architecture

- SDK: `DnsCheckClient`, `Groups` and `DnsRecords` services, typed models, internal HTTP/JSON.
- Fail-fast path validation for documented DNS Check constraints only.

## Sample Sync

[`samples/MonitorConsole`](samples/README.md) and [`samples/FileBasedProducts`](samples/README.md) must reflect **implemented** SDK behaviour only. Update them when adding API operations in the same PR (MonitorConsole for full operation coverage; FileBasedProducts for the file-based quick-start and CI smoke).

## Skills

### Configuration inventory

[`.cursor/settings.json`](.cursor/settings.json) enables Cursor plugin bundles for **dotnet-agent-skills** (`dotnet`, `dotnet-test`, `dotnet-nuget`). Plugin skills load from the Cursor plugin cache, **not** from `.agents/skills/`. Do not pin `gitRef` in settings unless the user explicitly asks; unpinned entries track current skills from official .NET plugin sources.

| Source | In this repo |
| --- | --- |
| Project skills | [`.agents/skills/`](.agents/skills/) (authored in git) |
| .NET plugin bundles | `dotnet`, `dotnet-test`, `dotnet-nuget` |
| `dotnet-inspect` companion | Vendored [`.agents/skills/dotnet-inspect/`](.agents/skills/dotnet-inspect/) ([richlander/dotnet-inspect](https://github.com/richlander/dotnet-inspect)); separate from the Microsoft plugin bundles |

### Project skills

| Skill | Use when |
| --- | --- |
| `implement-v1-api` | Adding documented DNS Check monitoring GET operations (models, services, tests, samples, docs) |
| `create-architectural-decision-record` | Creating or major-updating an ADR |
| `project-documentation` | Diátaxis and project-aware docs (README, `docs/`, NuGet readme, placement) |
| `code-review` | PR or branch review before merge (see `.cursor/commands/loop-code-review.md`) |
| `implementation-guardrails` | Non-trivial SDK work, refactors, analyzer/build fixes - root-cause and proportionality discipline |
| `dotnet-inspect` | Evidence-first .NET package and API investigation |
| `goals-review` | Auditing alignment with project goals and scope |

### Precedence (repository guidance wins)

| Topic | Use first | Plugin skill only when |
| --- | --- | --- |
| HTTP client surface | `implement-v1-api` + ADRs | `csharp-refactoring`, `dotnet-breaking-changes` for mechanical API changes |
| Implementation / architecture | `implementation-guardrails` + ADRs | `csharp-refactoring`, `csharp-expert`, `msbuild` for mechanical or build-specific work |
| Pre-merge review | `code-review` | - |
| Tests | `CONVENTIONS.md`, `.cursor/rules/testing.mdc` | `run-tests`, `platform-detection`, `code-testing`, `test-gap-analysis`; not `writing-mstest-tests` |
| NuGet / CPM | Explicit user approval in this file | `convert-to-cpm` when maintaining `Directory.Packages.props` |

### Curated plugin routing

| Skill or bundle | Use when |
| --- | --- |
| `run-tests` | Choosing correct `dotnet test` / MTP flags for this solution |
| `platform-detection` | Uncertain test platform before running or filtering |
| `code-testing` | Writing or repairing xUnit tests (respect repo assert and mock rules) |
| `test-gap-analysis` | Checking whether tests would catch a production change |
| `csharp-refactoring` | Behaviour-preserving refactors (pair with `dotnet-breaking-changes` if public API) |
| `msbuild` | Build failures, targets, binlogs (not routine feature work) |
| `convert-to-cpm` | Central package management changes |

### Central package management

Do not add or remove NuGet packages unless the user has explicitly instructed that work. When implementation **does** introduce packages, or when you are explicitly maintaining central versions:

- Add package versions only in `Directory.Packages.props`.
- Pin each newly introduced package at the **latest stable version** available when it is added.
- Before finishing dependency-related work, run `dotnet package list --outdated`, upgrade where appropriate, then run the full test suite after version changes.

## Task Routing

- **Code** (`src/`, `tests/`, `samples/`): `CONVENTIONS.md` and `implement-v1-api` when adding API surface.
- **Documentation** (`**/*.md` except `adr/`): `project-documentation` skill.
- **ADRs** (`adr/*.md`): ADR skill only.

## Not allowed without explicit instruction

- Add or remove NuGet packages (except updating central versions in `Directory.Packages.props` when the user explicitly asks you to maintain dependencies).
- Modify CI/CD behaviour.
- Commit secrets or API keys.

## Pull request workflow

Follow [plan/PULL_REQUEST_POLICY.md](plan/PULL_REQUEST_POLICY.md) and [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md).

Before opening a PR:

```bash
bash scripts/verify-no-em-dash.sh
dotnet format DnsCheck.slnx --verify-no-changes
dotnet build DnsCheck.slnx -c Release -warnaserror
dotnet test DnsCheck.slnx -c Release --no-build
```

Title shape: `[Type] Imperative summary (#NNN)` with labels from [plan/LABEL_STRATEGY.md](plan/LABEL_STRATEGY.md).

All agent-authored pull requests require human review before merge.

## Template variants

| Template | Repository |
| --- | --- |
| Generic C# OSS scaffold | [csharp-oss-template](https://github.com/markheydon/csharp-oss-template) |
| HTTP client SDK scaffold | [dotnet-api-client-template](https://github.com/markheydon/dotnet-api-client-template) |
| This repository | [dns-check-dotnet](https://github.com/markheydon/dns-check-dotnet) |

## Optional workflow removal

### Em dash CI rule

Run:

```bash
bash scripts/remove-no-em-dash-ci.sh
```

Or delete [`.github/workflows/no-em-dash.yml`](.github/workflows/no-em-dash.yml) manually.