# Identity Go-Live Assurance Core

A TypeScript library for modeling enterprise SSO and SCIM readiness work and
turning reviewed scenario outcomes into buyer-safe report snapshots.

[Architecture](docs/architecture.md) |
[Sample report](docs/sample-report.md) |
[Known limits](docs/known-limitations.md) |
[Commercial boundary](COMMERCIAL.md)

## What the library provides

- domain types for providers, claimed features, scenarios, outcomes, findings,
  evidence, and reports;
- a scenario catalog covering SAML, OIDC, JIT provisioning, SCIM lifecycle,
  group mapping, tenant isolation, certificate rollover, and auditability;
- provider-aware scenario selection;
- readiness scoring and publication assessment;
- executive-summary and Markdown report generation;
- clearly fake sample data for examples and downstream tests.

The library is the reusable domain layer. Customer portals, authentication,
evidence storage, background workers, and managed assessment operations belong
to the full application in
[`dantwoashim/SSM`](https://github.com/dantwoashim/SSM).

## Install and verify

The package currently builds from source rather than publishing through npm.

```bash
npm ci
npm run verify
npm run example:basic
```

`npm run verify` runs ESLint, TypeScript, Vitest, and the package build. Node.js
22 through 25 is supported by the package manifest.

## Example

```ts
import {
  buildPublicationAssessment,
  computeReadinessScore,
  formatExecutiveSummary,
  sampleReportSnapshot,
  selectScenarios,
  toMarkdown,
} from "identity-go-live-assurance-core";

const scenarios = selectScenarios("entra", [
  "sp-initiated-sso",
  "scim-deactivate",
  "group-role-mapping",
]);

const assessment = buildPublicationAssessment(sampleReportSnapshot);
const score = computeReadinessScore(sampleReportSnapshot);
const summary = formatExecutiveSummary(sampleReportSnapshot);
const report = toMarkdown(sampleReportSnapshot);

console.log({ scenarios, assessment, score, summary, report });
```

A runnable version is available at
[`examples/basic-report.mjs`](examples/basic-report.mjs).

## Repository map

| Path | Responsibility |
| --- | --- |
| `src/lib/types.ts` | Public domain model |
| `src/lib/scenarios.ts` | Scenario catalog and selection helpers |
| `src/lib/report.ts` | Scoring, publication checks, summaries, and Markdown |
| `src/lib/sample-data.ts` | Demonstration snapshot |
| `examples` | Runnable package usage |
| `docs` | Architecture, scope, limitations, and sample output |

## Scope

The package organizes and reports reviewed test results. Live tenant execution,
evidence collection, compliance judgment, and procurement approval remain the
responsibility of the delivery team using it. The API is at `0.1.0` and may
change before a stable release.

## Contributing and security

Read [`CONTRIBUTING.md`](CONTRIBUTING.md) before opening a pull request. Report
security-sensitive issues through [`SECURITY.md`](SECURITY.md).

## License

Apache-2.0. See [`LICENSE`](LICENSE). Product naming and commercial-service
boundaries are described in [`NOTICE`](NOTICE) and [`COMMERCIAL.md`](COMMERCIAL.md).
