# DnsCheck.Client documentation

Unofficial .NET client for the [DNS Check monitoring API](https://www.dnscheck.co/api). These pages are for **library adopters** (install, register the client, call monitoring operations). They cover installation, authentication, and the SDK operations mapped to the upstream v1 GET API. Contributor setup, conventions, and agent skills live in the repository root (`CONTRIBUTING.md`, `CONVENTIONS.md`, `AGENTS.md`).

**New here?** Start with [Getting started](getting-started.md) (DI registration, exceptions, and .NET 10+ file-based apps).

## Guides

| Document | Purpose |
|----------|---------|
| [getting-started.md](getting-started.md) | Install the package, construct the client, and handle exceptions |
| [authentication.md](authentication.md) | API keys and environment variables |
| [api-coverage.md](api-coverage.md) | SDK vs upstream API |

## Related links

- [Repository README](https://github.com/markheydon/dns-check-dotnet/blob/main/README.md)
- [NuGet package](https://www.nuget.org/packages/DnsCheck.Client/)
- [Samples](https://github.com/markheydon/dns-check-dotnet/blob/main/samples/README.md) - MonitorConsole and FileBasedProducts
- [DNS Check API documentation](https://www.dnscheck.co/api)

Contributor-only notes (for example CI live smoke) live under [`contributing/`](contributing/ci-live-smoke.md) in the repository and are excluded from this site build.
