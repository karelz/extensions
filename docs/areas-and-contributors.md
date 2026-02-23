# Repository Areas and Contributors

This document describes the major functional areas of this repository, the teams that own each area, and the notable contributors based on recent commit history.

## Areas Overview

The repository is organized into the following major functional areas:

| Area | Team | Key Libraries / Paths |
|------|------|-----------------------|
| [AI](#ai) | `@dotnet/dotnet-extensions-ai` | `Microsoft.Extensions.AI`, `Microsoft.Extensions.AI.*` |
| [AI Evaluation](#ai-evaluation) | `@dotnet/dotnet-extensions-ai-evaluation` | `Microsoft.Extensions.AI.Evaluation.*` |
| [AI Templates](#ai-templates) | `@dotnet/dotnet-extensions-ai-templates` | `src/ProjectTemplates` |
| [Caching](#caching) | `@dotnet/dotnet-extensions-caching-hybrid` | `Microsoft.Extensions.Caching.Hybrid` |
| [Compliance](#compliance) | `@dotnet/dotnet-extensions-compliance` | `Microsoft.Extensions.Compliance.*`, `Microsoft.Gen.ComplianceReports` |
| [Configuration](#configuration) | `@dotnet/dotnet-extensions-configuration` | `Microsoft.Extensions.Options.Contextual`, `Microsoft.Gen.ContextualOptions` |
| [Fundamentals](#fundamentals) | `@dotnet/dotnet-extensions-fundamentals` | `Microsoft.Extensions.AsyncState`, `Microsoft.Extensions.DependencyInjection.AutoActivation`, `Microsoft.Extensions.ObjectPool.DependencyInjection`, `Microsoft.Extensions.TimeProvider.Testing`, `Microsoft.AspNetCore.AsyncState`, `Microsoft.AspNetCore.HeaderParsing` |
| [Hosting](#hosting) | `@dotnet/dotnet-extensions-hosting` | `Microsoft.AspNetCore.Testing`, `Microsoft.Extensions.Hosting.Testing` |
| [Resilience](#resilience) | `@dotnet/dotnet-extensions-resilience` | `Microsoft.Extensions.Resilience`, `Microsoft.Extensions.Http.Resilience`, `Microsoft.Extensions.Diagnostics.Probes` |
| [Resource Monitoring](#resource-monitoring) | `@dotnet/dotnet-extensions-resourcemonitoring` | `Microsoft.Extensions.Diagnostics.ResourceMonitoring`, `Microsoft.Extensions.Diagnostics.HealthChecks.*` |
| [Telemetry](#telemetry) | `@dotnet/dotnet-extensions-telemetry` | `Microsoft.Extensions.Telemetry`, `Microsoft.Extensions.Http.Diagnostics`, `Microsoft.Extensions.Diagnostics.ExceptionSummarization`, `Microsoft.AspNetCore.Diagnostics.Middleware`, `Microsoft.Gen.Logging`, `Microsoft.Gen.Metrics`, `Microsoft.Gen.MetricsReports` |
| [Analyzers](#analyzers) | `@dotnet/dotnet-extensions-analyzers` | `Microsoft.Analyzers.Extra`, `Microsoft.Analyzers.Local`, `Microsoft.Extensions.StaticAnalysis` |
| [Infrastructure](#infrastructure) | `@dotnet/dotnet-extensions-infra` | Build scripts, pipelines, `eng/`, `docs/`, `.github/` |

---

## AI

**Team:** `@dotnet/dotnet-extensions-ai`

Abstractions and middlewares for working with generative AI models and services. Includes chat completion, embeddings, tool calling, OpenTelemetry integration, and middleware pipelines.

**Libraries:**
- `Microsoft.Extensions.AI` — Core AI middleware and pipeline
- `Microsoft.Extensions.AI.Abstractions` — Shared abstractions (IChatClient, IEmbeddingGenerator, etc.)
- `Microsoft.Extensions.AI.OpenAI` — OpenAI integration

**Recent contributors:**
- Stephen Toub
- Jose Perez Rodriguez
- Flávio Coutinho da Costa
- Reuben Bond
- Tomáš Wiesner
- Alexander Köplinger
- Eirik Tsarpalis
- Eric Chapman
- Eric StJohn

---

## AI Evaluation

**Team:** `@dotnet/dotnet-extensions-ai-evaluation`

Tooling and libraries for evaluating the quality, safety, and reliability of AI model outputs.

**Libraries:**
- `Microsoft.Extensions.AI.Evaluation` — Core evaluation abstractions
- `Microsoft.Extensions.AI.Evaluation.NLP` — NLP-based evaluation metrics
- `Microsoft.Extensions.AI.Evaluation.Quality` — Quality metrics
- `Microsoft.Extensions.AI.Evaluation.Reporting` — Evaluation reporting
- `Microsoft.Extensions.AI.Evaluation.Reporting.Azure` — Azure-backed reporting
- `Microsoft.Extensions.AI.Evaluation.Safety` — Safety evaluation
- `Microsoft.Extensions.AI.Evaluation.Console` — CLI for running evaluations

**Recent contributors:**
- Jeff Handley
- Genevieve Warren

---

## AI Templates

**Team:** `@dotnet/dotnet-extensions-ai-templates`

Project templates for getting started with AI-powered .NET applications.

**Paths:** `src/ProjectTemplates`, `test/ProjectTemplates`

**Recent contributors:**
- Jeff Handley

---

## Caching

**Team:** `@dotnet/dotnet-extensions-caching-hybrid`

High-performance hybrid cache combining in-process (L1) and out-of-process (L2) caching strategies.

**Libraries:**
- `Microsoft.Extensions.Caching.Hybrid` — Hybrid cache implementation

**Recent contributors:**
- Stephen Toub
- Eirik Tsarpalis

---

## Compliance

**Team:** `@dotnet/dotnet-extensions-compliance`

Mechanisms to help manage application data according to privacy regulations and policies, including a data annotation framework, audit report generation, and telemetry redaction.

**Libraries:**
- `Microsoft.Extensions.Compliance.Abstractions` — Data classification and annotation
- `Microsoft.Extensions.Compliance.Redaction` — PII redaction for logs and telemetry
- `Microsoft.Extensions.Compliance.Testing` — Compliance testing utilities
- `Microsoft.Gen.ComplianceReports` — Source generator for audit reports

**Recent contributors:**
- Jose Perez Rodriguez

---

## Configuration

**Team:** `@dotnet/dotnet-extensions-configuration`

Extends the .NET Options model to enable contextual configuration and experimentation in production.

**Libraries:**
- `Microsoft.Extensions.Options.Contextual` — Contextual options
- `Microsoft.Gen.ContextualOptions` — Source generator for contextual options

**Recent contributors:**
- Jose Perez Rodriguez

---

## Fundamentals

**Team:** `@dotnet/dotnet-extensions-fundamentals`

Core utility libraries used across other areas of the repository.

**Libraries:**
- `Microsoft.Extensions.AsyncState` — Async ambient state
- `Microsoft.AspNetCore.AsyncState` — ASP.NET Core async state
- `Microsoft.AspNetCore.HeaderParsing` — High-performance HTTP header parsing
- `Microsoft.Extensions.DependencyInjection.AutoActivation` — Auto-activation for DI
- `Microsoft.Extensions.ObjectPool.DependencyInjection` — DI-integrated object pooling
- `Microsoft.Extensions.TimeProvider.Testing` — Testing utilities for TimeProvider
- `src/Shared` — Shared utilities used across libraries

**Recent contributors:**
- Peter Waldschmidt
- Peder Holdgaard Pedersen
- Kryštof Suchánek

---

## Hosting

**Team:** `@dotnet/dotnet-extensions-hosting`

Testing utilities and extensions for ASP.NET Core and hosted services.

**Libraries:**
- `Microsoft.AspNetCore.Testing` — ASP.NET Core testing helpers
- `Microsoft.Extensions.Hosting.Testing` — Generic host testing utilities

**Recent contributors:**
- Jose Perez Rodriguez

---

## Resilience

**Team:** `@dotnet/dotnet-extensions-resilience`

Builds on top of the popular Polly library to provide sophisticated resilience pipelines to make applications robust to transient errors.

**Libraries:**
- `Microsoft.Extensions.Resilience` — Core resilience patterns
- `Microsoft.Extensions.Http.Resilience` — HTTP client resilience (retry, circuit breaker, hedging)
- `Microsoft.Extensions.Diagnostics.Probes` — Kubernetes liveness/readiness probes

**Recent contributors:**
- Luis Sena
- Jiri Cincura ↹

---

## Resource Monitoring

**Team:** `@dotnet/dotnet-extensions-resourcemonitoring`

Monitors system resource utilization and provides health check integrations.

**Libraries:**
- `Microsoft.Extensions.Diagnostics.ResourceMonitoring` — CPU/memory resource monitoring
- `Microsoft.Extensions.Diagnostics.ResourceMonitoring.Kubernetes` — Kubernetes-aware resource monitoring
- `Microsoft.Extensions.Diagnostics.HealthChecks.Common` — Common health check utilities
- `Microsoft.Extensions.Diagnostics.HealthChecks.ResourceUtilization` — Resource utilization health checks

**Recent contributors:**
- Amadeusz Lechniak

---

## Telemetry

**Team:** `@dotnet/dotnet-extensions-telemetry`

Sophisticated telemetry facilities providing enhanced logging, metering, tracing, and latency measurement.

**Libraries:**
- `Microsoft.Extensions.Telemetry` — Core telemetry enrichment
- `Microsoft.Extensions.Telemetry.Abstractions` — Telemetry abstractions
- `Microsoft.Extensions.Http.Diagnostics` — HTTP client/server diagnostics
- `Microsoft.Extensions.Diagnostics.ExceptionSummarization` — Exception summarization for telemetry
- `Microsoft.Extensions.Diagnostics.Testing` — Telemetry testing utilities
- `Microsoft.Extensions.AmbientMetadata.Application` — Application ambient metadata
- `Microsoft.AspNetCore.Diagnostics.Middleware` — Diagnostics middleware for ASP.NET Core
- `Microsoft.Gen.Logging` — High-performance logging source generator
- `Microsoft.Gen.Metrics` — Metrics source generator
- `Microsoft.Gen.MetricsReports` — Metrics report generation
- `Microsoft.Gen.MetadataExtractor` — Metadata extraction generator

**Recent contributors:**
- Dmytro Bohdanov

---

## Analyzers

**Team:** `@dotnet/dotnet-extensions-analyzers`

Curated static analysis settings and Roslyn analyzers to help improve code quality.

**Libraries:**
- `Microsoft.Analyzers.Extra` — Extended Roslyn analyzers
- `Microsoft.Analyzers.Local` — Repository-internal Roslyn analyzers
- `Microsoft.Extensions.StaticAnalysis` — Static analysis settings NuGet package

**Recent contributors:**
- Jose Perez Rodriguez
- Eric StJohn

---

## Infrastructure

**Team:** `@dotnet/dotnet-extensions-infra`

Build scripts, CI/CD pipelines, tooling, and repository infrastructure.

**Paths:** `eng/`, `docs/`, `.github/`, `scripts/`, `*.yml`, `*.ps1`, `*.sh`, `*.cmd`

**Recent contributors:**
- William Godbe
- Evgeny Fedorov
- Jeff Handley

---

## See Also

- [CODEOWNERS](../.github/CODEOWNERS) — Authoritative list of code ownership by path
- [CONTRIBUTING.md](../CONTRIBUTING.md) — Contribution guidelines
- [Building](building.md) — Build and test instructions
