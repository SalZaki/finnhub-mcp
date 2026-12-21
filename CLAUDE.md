# CLAUDE.md

Guidance for AI coding agents Claude Code, Cursor, etc. working in this repository.

## Project overview

`finnhub-mcp` is a Model Context Protocol (MCP) server, built on the official `ModelContextProtocol` C# SDK, that exposes Finnhub's financial-data APIs to MCP-compatible clients (Claude Desktop, IDE assistants, agents). The server supports HTTP and STDIO transports and follows Clean Architecture across three projects.

## Build, test, run

```bash
dotnet build                                  # build all projects
dotnet test                                   # run all xUnit test projects
dotnet test --settings coverlet.runsettings   # tests with coverage
dotnet format                                 # apply formatting + analyzers
dotnet watch --project src/FinnHub.MCP.Server # hot reload (HTTP transport)
dotnet run --project src/FinnHub.MCP.Server             # HTTP on :8080
dotnet run --project src/FinnHub.MCP.Server -- --stdio  # STDIO transport
```

- `TreatWarningsAsErrors` is enabled in `Directory.Build.props` - any analyzer or compiler warning fails the build. Don't suppress warnings; fix them.
- The Finnhub API key is read from the `FINNHUB_API_KEY` environment variable, or from `dotnet user-secrets` (`FinnHub:ApiKey`) in `Development`. A legacy `.env` (loaded by `DotNetEnv` in `Development`) is still honoured as a fallback, but it is git-ignored and a `pre-commit` hook blocks it from being staged. Never hardcode the key or commit `.env`.
- After a fresh clone: `dotnet tool restore && dotnet husky install` - otherwise the local commit-msg hook isn't wired.

## Project layout

```
src/
├── FinnHub.MCP.Server/                # ASP.NET Core host, MCP transport, Tools, Resources
├── FinnHub.MCP.Server.Application/    # Domain models, queries, services, exceptions
└── FinnHub.MCP.Server.Infrastructure/ # Finnhub HTTP client, DTOs, JSON context, DI
tests/
├── FinnHub.MCP.Server.Application.Tests.Unit/
├── FinnHub.MCP.Server.Infrastructure.Tests.Unit/
├── FinnHub.MCP.Server.Tests.Unit/
└── FinnHub.MCP.Server.Tests.LiveSmoke/   # excluded from normal CI, see Live smoke
```

Dependency direction: `Server` → `Application` ← `Infrastructure`. The `Application` project must not reference `Server` or `Infrastructure`.

## Conventions

- **Conventional Commits** — release-please depends on them. Enforced by a Husky.Net `commit-msg` hook locally **and** the `PR Title` GitHub Action server-side. Allowed types (mirrors `.release-please-config.json`): `feat`, `fix`, `perf`, `refactor`, `revert`, `style`, `build`, `ci`, `chore`, `docs`, `test`. Breaking changes via `!` or a `BREAKING CHANGE:` footer.
  - **`release:` is NOT an allowed type.** release-please's own release PR uses `chore(release): release X.Y.Z` (PR #171 was rejected for using `release:`).
  - Don't `git commit --no-verify`; the server-side PR-title check rejects the merge anyway.
- **Source-generated JSON only** — every DTO must have an entry in the `JsonSerializerContext` partial class in `Infrastructure/Serialization`. No reflection-based `JsonSerializer.Serialize<T>` without a context (it defeats AOT and inflates startup).
- **Strongly-typed options** — bind from `appsettings.json` via `IOptions<T>` with data-annotation validation on startup.
- **Input validation at the tool boundary** — regex-based length and character constraints on every tool argument. `search-symbol` is the pattern.
- **Tests use NSubstitute** — not Moq, and no other mocking library. Existing patterns in `tests/` are authoritative.
- **HTTP** — use the typed `HttpClient` registered in `Infrastructure`; no third-party HTTP client.
- **Branch naming** — `<type>/<short-description>`, matching the Conventional Commits type the PR will land as (e.g. `feat/get-calendar-earnings-dispatch`).

## Adding a new MCP tool (recipe)

1. **Define the tool** in `src/FinnHub.MCP.Server/Tools/<Group>/`. Mirror `Tools/Search/SearchSymbolTool.cs`.
2. **Add input validation** with `[GeneratedRegex]` patterns and length bounds matching the existing style.
3. **Add the request and response DTOs** in `Infrastructure/Dtos/` and register both in `JsonSerializerContext`.
4. **Add an Application service / query** in `Application/<Feature>/`.
5. **Register everything in DI** — `Server/Program.cs` for the tool, `Infrastructure/Extensions/` for the client/services.
6. **Write unit tests in all three test projects** — tool, application and infrastructure level, with NSubstitute mocks at the boundary under test.
7. **MANDATORY: capture a real Finnhub response** at `tests/Fixtures/finnhub/<endpoint>-<ticker>.json` via `tests/Fixtures/finnhub/capture.sh` (needs `FINNHUB_API_KEY`), and write at least one client test that loads it through `Fixture.LoadFinnHub("name")`. Synthetic-payload-only client tests are not acceptable: they passed and then broke live twice (mixed-type values in `/stock/metric`, PR #166; null `change`/`percent_change` in `/quote`, PR #167). Each Infrastructure test csproj copies the fixtures to its bin directory; refresh them when Finnhub changes a shape.
8. **MANDATORY: assert the on-wire URL** in the client test: `Assert.Equal("https://finnhub.io/api/v1/stock/profile2?symbol=AAPL", _handler.LastRequest!.RequestUri!.AbsoluteUri);`. See the `Hits<...>Endpoint` tests in each `Clients/<Group>/*Tests.cs`.
9. **MANDATORY: live-smoke against real Finnhub** with the running server before marking the PR ready. Mocks don't catch URL-resolution, redirect, header or auth issues.
10. **Update README.md** "Currently Available" section.

A **resource** has the same shape but lives in `Server/Resources/<Group>/` and is exposed via `finnhub://resources/<name>`. Resources are read-only and should be cacheable.

## Debugging discipline

When a live error is reported, the **first** step is to read the actual server log / stack trace, not to guess the most plausible explanation from reading the code. Skipping this cost a full release cycle (PR #166 fixed a real bug but not the reported one; PR #169 was the actual fix). Details: `CONTRIBUTING.md` → "Debugging discipline".

## Performance & token discipline

This server is consumed by LLMs — tokens are the constraint, not latency.

- **Default to slim projections.** Return a curated summary by default; `view: "full"` opts into the raw payload.
- **Aggregate server-side.** Don't return 250 candle rows when a summary stat is what the LLM wants.
- **Cache by mutability tier.** Profile data (24h), financials (1h), quotes (10s). Use `HybridCache` with an explicit TTL per endpoint.

## Resilience

The Finnhub HTTP clients are wired with hand-rolled Polly v8 policies (`Microsoft.Extensions.Http.Polly` + `Polly`) in `ServiceCollectionExtension.cs` — a retry policy and a circuit breaker registered per client via `AddPolicyHandler`. Don't add ad-hoc `try/catch` around HTTP calls; configure these policies instead. We deliberately do **not** use `Microsoft.Extensions.Http.Resilience.AddStandardResilienceHandler` — keeping the policies explicit makes the 403/401 premium-gating and the rate-limit-header observation handler obvious; that package is intentionally unreferenced.

The retry policy (3 attempts) retries transient/5xx responses, `HttpRequestException`, and **only timeout-caused** `TaskCanceledException` (`ex.InnerException is TimeoutException`) — a caller cancellation propagates immediately instead of burning ~14s of backoff on a request nobody is waiting for. Backoff is `2^n` seconds plus up to 1s of jitter, so concurrent clients don't retry in lockstep during a 5xx storm.

For 403/401 responses (premium-locked endpoints, premium-gated `/stock/symbol` exchanges): excluded from both the retry and the circuit breaker — they are permanent per-key failures. The clients surface them as a typed `ApiClientPremiumRequiredException`; do **not** retry through Polly.

## HTTP clients and URI resolution

Two URL-construction patterns exist. Both work; **don't mix them by accident**:

- **Absolute** — `FinnHubSearchApiClient.BuildRequestUri` concatenates `BaseUrl + endpoint` manually. Slash-tolerant in either direction.
- **Relative-with-slashed-BaseAddress** — all six Wave A/B clients send `new HttpRequestMessage(Get, "stock/profile2?…")`. This relies on `HttpClient.BaseAddress` having a **trailing slash**. Per RFC 3986, without it the last path segment is _replaced_ (`/api/v1` + `stock/profile2` → `/api/stock/profile2`, dropping `/v1` silently — it surfaces as `InvalidResponse` from deserializing the Finnhub landing page).

`ConfigureFinnHubClient` in `ServiceCollectionExtension.cs` appends the trailing slash if the configured `BaseUrl` lacks one. **Do not strip that normalization in a cleanup PR** — it looks like dead code but is load-bearing (PR #169).

## CI & releases — single-branch, release-please on `main`

`main` is the only long-lived branch: feature/fix/ci PRs land on it (squash or merge) and release-please cuts releases from it. **There is no `release` branch. Don't recreate it or re-add a `main → release` promotion step**; that model was retired on 2026-06-27 after it caused a squash-promotion empty release and an accidental branch deletion while cutting v1.21.0. `CONTRIBUTING.md` → "Release flow" still describes the retired model; this section is the current one.

- `.github/workflows/dotnet.yml` — format + build + tests on every push to `main` and every PR targeting `main`.
- `.github/workflows/release.yml` — on push to `main` (+ `workflow_dispatch`): release-please opens/updates a `chore(release): release X.Y.Z` PR (branch `release-please--branches--main`) with the version bump + CHANGELOG. No separate `validate` job.
- `.github/workflows/pr-title.yml` — validates PR titles against Conventional Commits.

**Shipping a release:** merge the release-please PR → tag `vX.Y.Z` + GitHub Release + 6-platform binaries + npm publish (all 7 packages). release-please bumps off the conventional-commit titles since the last release (`fix:` → patch, `feat:` → minor); no special merge discipline is needed.

- `CHANGELOG.md` and `.release-please-manifest.json` are release-please-managed; don't edit them by hand.
- npm publishing is **tokenless via OIDC trusted publishing** (configured per package on npmjs.com) — no `NPM_TOKEN`. The `publish-npm` job has `id-token: write` + `--provenance`, and a smoke-pack guard runs before publish.
- `main` is protected by ruleset 5687245 (require signatures, no force-push, no deletion; owner bypass). Requiring the CI status checks on `main` is recommended but not yet enabled.

## Coverage

Codecov enforces a **project floor of 85% line** and a **patch floor of 80% line** on every PR. `Program.cs` (`ExcludeByFile` in `coverlet.runsettings`) and `ServiceCollectionExtension.cs` (`[ExcludeFromCodeCoverage]`) are excluded, because only the live-smoke host bootstrap tests them meaningfully.

If coverage drops below a floor: add tests (preferred); or, for genuinely untestable code such as DI wiring, add `[ExcludeFromCodeCoverage]` and document why; or admin-merge with explicit justification.

## Live smoke

`.github/workflows/live-smoke.yml` runs daily at 07:00 UTC and on `workflow_dispatch`. It boots the server in-process via `WebApplicationFactory<Program>`, walks every MCP tool with `AAPL` (plus the unknown-symbol case for `get-quote`), and asserts success or a tolerated typed failure (`PremiumRequired` / `NotFound`). On failure it opens an `upstream-drift` issue.

The project is `tests/FinnHub.MCP.Server.Tests.LiveSmoke/`, tagged `[Trait("Category", "LiveSmoke")]`; CI's `dotnet test` excludes it with `--filter "Category!=LiveSmoke"` to protect the Finnhub quota. Runbook: `CONTRIBUTING.md` → "Live-smoke runbook".

## Planning and issues

Roadmap and design notes live in `.planning/specs/` (`01-product-surface.md`, `02-distribution.md`); treat them as authoritative. Intermediate working files there are gitignored.

All development is tracked through GitHub Issues in a strict hierarchy: **Epic → Feature → User Story → Sub-task**. Read [`docs/ISSUE_WORKFLOW.md`](docs/ISSUE_WORKFLOW.md) before creating or editing issues; it has the templates, labels, naming, parent linking and quality bar. The rules that get broken:

- Every PR that ships scope references an issue (`Closes #N`). A reactive one-off bug fix is the only exception, and a non-trivial one gets an issue afterwards.
- Never put a User Story directly under an Epic; file the intermediate Feature even if its content is `TBD`.
- Link parents **both** ways: GitHub native sub-issues and a `Parent <Level>: #N` first line in the body.
- Use the YAML forms in `.github/ISSUE_TEMPLATE/`. Don't bring back the markdown templates (`epic.md`, `feature.md`, `user_story.md`, `task.md`); they shadow the YAML forms (PR #188).
- Every Epic is assigned to a GitHub Milestone (`M1 — Token-Conscious Tool Fabric`, `M2 — Distribution & Hosting`, `M3 — Production Hardening`). File a new Epic only for a genuinely new milestone-sized initiative.
- No filler words, testable Given/When/Then acceptance criteria, and `TBD` instead of invented requirements.

## AI agent skills

Prefer `/code-review` before merge, `/security-review` for `FINNHUB_API_KEY` handling and the external HTTP boundary, `superpowers:systematic-debugging` for root-cause work, and `superpowers:brainstorming` / `superpowers:writing-plans` before a feature. Browser-driven skills don't apply; this server has no UI.
