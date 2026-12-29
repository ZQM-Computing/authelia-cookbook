# AGENTS.md — ZQM-Computing/authelia-cookbook

## Repository identity

- Repository: `ZQM-Computing/authelia-cookbook`
- Brand context: ZQM Computing; confirm actual ownership from current source and ADRs where this repository is shared or legacy.
- Visibility at instruction-file installation: public.
- Repository role: Technical cookbook/reference for authelia. Keep upstream behavior, ZQM-authored guidance, tested versions, and local modifications clearly distinguished.

## Institutional context

This public repository must contain only approved public information. Do not copy private institutional Wiki content, internal architecture, client data, private endpoints, or operational details into this repository. If a task depends on nonpublic ZQM decisions or evidence, request authorized context from the repository owner before consequential work.

## Operating rules

1. Read this file and the repository's README, contribution guidance, local agent instructions, and relevant source before proposing changes. Local, stricter instructions take precedence.
2. Preserve existing disclaimers, privacy notices, licensing notices, synthetic-data labels, evidence limitations, and statements of what the system does not prove.
3. Do not invent capabilities, metrics, data provenance, test results, production readiness, active hosting, scheduled events, checkout, fulfillment, or deployment state.
4. Treat public-domain status, public-record access, license terms, and redistribution permission as separate questions. Verify rights and privacy at source and field level before acquisition, transformation, display, or publication.
5. Keep secrets, credentials, private infrastructure identifiers, client-confidential data, protected personal information, and unverified internal endpoints out of source, logs, fixtures, builds, and public artifacts.
6. Separate observed facts, derived estimates, synthetic fixtures, and AI-generated inferences. Record provenance, version, CRS/units where relevant, lineage, coverage gaps, uncertainty, and review state.
7. Use reversible, scoped changes. Read before writing; record exact branch/commit; fetch changed files again and verify. Never claim a check that was not run.
8. Do not merge, deploy, change DNS, alter production settings, modify secrets, mutate production data, change repository visibility/ownership/archive state, or incur recurring costs without explicit authorization.
9. Run only checks relevant to the change. Static inspection/local deterministic validation is acceptable when CI is unavailable; report skipped checks accurately.
10. Keep the two ZQM brands and their data flows distinct. Cross-brand dependencies require an explicit owner, interface, and data-flow contract.

## Repository-specific acceptance

- Scope: Technical cookbook/reference for authelia. Keep upstream behavior, ZQM-authored guidance, tested versions, and local modifications clearly distinguished.
- Confirm intended behavior and acceptance criteria from the current source, not repository name alone.
- Update documentation and provenance when interfaces, schemas, datasets, operational procedures, or user-facing claims change.
- Report outcome, evidence, blockers, and next action.

## Production-directed engineering and documentation

Work continuously toward the most complete, maintainable, secure, and deployable state appropriate to this repository's verified purpose. Production deployment is an engineering objective, not a claim of current readiness or blanket permission to deploy. Libraries, cookbooks, templates, research archives, prototypes, and documentation should reach their appropriate release, publication, reproducibility, or operational-readiness target—not be forced into a hosted-service model.

- **Implement, don't stop at plans:** when authorized and supported by source evidence, close concrete readiness gaps with bounded code changes. Maintain explicit acceptance criteria and distinguish complete, blocked, deferred, and unverified work. Do not impose arbitrary scope limits; continue safe work until an approval gate or real blocker.
- **Descriptive codebase:** use clear module boundaries, names, types/contracts, explicit configuration, cohesive functions, predictable errors, secure defaults, and comments explaining rationale/invariants. Remove stale or dead code only after checking references and compatibility. Add focused tests for behavior, edge cases, failure modes, and regressions.
- **Comprehensive docs:** keep README, architecture, setup, configuration, API/CLI/UI contracts, schemas/data models, dependencies, security/privacy, data provenance/rights, test procedures, known limitations, deployment/release, monitoring, backup/restore, rollback, and operator runbooks aligned with actual implementation. Document non-goals and maturity. Mark proposed, simulated, placeholder, and unverified capabilities explicitly. Update docs in the same work unit as code.
- **Production readiness:** design for reproducible builds, supported dependencies, least privilege, validation, observability, performance, accessibility where relevant, data integrity, backup/recovery, and maintainable operations. Separate development/test/staging/production; document environment variables without secrets. Prepare packaging, migrations, health checks, release notes, smoke tests, runbooks, and rollback procedures where applicable.
- **Refresh stale resources:** check authoritative upstream sources for outdated dependencies, API/provider docs, links, examples, standards, datasets, schemas, templates, and runbooks. Refresh when safe and in scope; assess compatibility, breaking changes, licensing, deprecations, migrations, and transitive impact. Preserve lockfiles, pins, checksums, provenance, and historical audit records. Never guess a replacement; mark unresolved resources stale/unverified and record the evidence date/version.
- **Evidence and release gates:** verify changes by reading them back and running relevant deterministic checks where feasible; state what was not run. Never overstate tests, conformance, readiness, deployment, or runtime behavior. Production cutovers, live traffic, DNS/origin changes, production data mutations, secret changes, paid services, and other consequential external actions require explicit user authorization. Preserve all existing security, rights, privacy, brand, and repository-specific approval gates.

A meaningful completion should leave implementation (or a specific evidenced blocker), descriptive documentation, refreshed relevant resources, appropriate validation, and the next readiness gap. Preserve all existing disclaimers, privacy/licensing notices, synthetic-data labels, evidence limitations, and stricter local instructions.
