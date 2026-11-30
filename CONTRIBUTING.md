# Contributing to DnsCheck.Client

Thanks for your interest.

This project provides an unofficial .NET SDK for the [DNS Check monitoring API](https://www.dnscheck.co/api).

## Before You Start

- Read [GOALS.md](GOALS.md), [SCOPE.md](SCOPE.md), [CONVENTIONS.md](CONVENTIONS.md), and [VERSIONING.md](VERSIONING.md).
- Read [plan/MONITORING_API_REFERENCE.md](plan/MONITORING_API_REFERENCE.md) when adding API operations.

## Development Setup

Requirements:

- .NET 8.0 SDK (`net8.0` target).
- .NET 10.0 SDK (primary for samples). `global.json` pins `10.0.400` with `rollForward: latestPatch` within the 10.0.400 feature band.

```bash
dotnet clean DnsCheck.slnx && \
dotnet restore DnsCheck.slnx && \
dotnet build DnsCheck.slnx --no-restore --configuration Release -warnaserror && \
dotnet test DnsCheck.slnx --no-build --configuration Release
```

Verify formatting and em-dash policy:

```bash
bash scripts/verify-no-em-dash.sh
dotnet format DnsCheck.slnx --verify-no-changes
```

## Dev Container

Open the repository in **GitHub Codespaces** or the **Dev Container** (`.devcontainer/devcontainer.json`).

The configuration uses the **.NET 10** devcontainer image for the base tooling, plus the **dotnet** devcontainer feature with `additionalVersions: 8.0`. Both SDKs are required: the library targets **net8.0** and **net10.0**, and `dotnet test` must build and run tests for each target framework. The image alone would not satisfy the **net8.0** target without the feature.

On create, the container installs HTTPS dev certificates and agent-oriented CLI features (`dev-agent-tools`, `cursor-cli`, GitHub CLI). Host requirements are modest (**2 GiB** RAM minimum in `hostRequirements`). Run restore, build, and test using the commands in **Development Setup** when you need them; nothing runs automatically on container start except dev-cert trust.

For HTTPS from a Dev Container on WSL with a Windows browser, export the public cert with `bash scripts/export-dev-cert-for-windows-host.sh` and follow the printed Windows import steps (output under `.local/`, gitignored).

CI exercises the live public example group on every build via the file-based sample:

```bash
dotnet run samples/FileBasedProducts/GetExampleGroup.cs
```

Optional MonitorConsole smoke (local or GitHub Actions on `main` pushes, schedule, or manual dispatch when `DNSCHECK_API_KEY` is configured):

```bash
dotnet run --project samples/MonitorConsole -- --run-all
```

To enable authenticated smoke in GitHub Actions, add the `DNSCHECK_API_KEY` repository secret. See [docs/contributing/ci-live-smoke.md](docs/contributing/ci-live-smoke.md).

## Pull Requests

Follow [plan/PULL_REQUEST_POLICY.md](plan/PULL_REQUEST_POLICY.md) and [plan/LABEL_STRATEGY.md](plan/LABEL_STRATEGY.md).

## Code of Conduct

By participating, you agree to [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
