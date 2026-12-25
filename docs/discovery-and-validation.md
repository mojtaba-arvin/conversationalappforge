# Discovery and validation

## Purpose

This document records questions and proposed validation expectations that remain open for the ConversationalAppForge product concept. It is not an approved execution plan, technical specification, architecture, security certification, or release gate.

## Users and application types

- Who is the primary buyer and day-to-day user?
- Which application types and complexity levels should be supported first?
- Which users are comfortable reviewing code, and which need more guided explanations?
- Which development tasks are most valuable to perform conversationally?
- What should count as a working application for each supported use case?

## Natural-language requirements

- How should users describe application goals, workflows, roles, data, and constraints?
- How are ambiguous, incomplete, or contradictory requirements clarified?
- What requirement summary should users approve before generation?
- How are assumptions and scope changes recorded across a conversation?
- Which languages and natural-language forms are in scope?

## Generated code and iterative changes

- Which programming languages, frameworks, and application patterns are required?
- How can users inspect, edit, export, and version generated source code?
- How are changes explained and their effects on existing behavior assessed?
- What rollback and recovery behavior is needed after a change?
- How are dependencies, licenses, and generated artifacts reviewed?

## Data and integrations

- What application data behaviors are required?
- Which databases, storage systems, APIs, or integrations are relevant?
- How are schemas, migrations, data ownership, and retention represented?
- How are integration permissions and credentials requested, stored, and revoked?
- Which external data-processing services may be involved?

## Security and trust

- How are authentication, authorization, secrets, and access boundaries reviewed?
- What security checks should run on generated code and configuration?
- How are unsafe requirements, insecure defaults, and exposed credentials prevented?
- What review is needed before an application handles sensitive or regulated data?
- How are vulnerabilities and dependency issues communicated to users?

## Validation and release readiness

- Which tests are expected before an application can be considered usable?
- How are test results, errors, and known limitations shown to users?
- Which changes require explicit review or approval?
- What is the distinction between preview, development, staging, and production deployment?
- How are backups, rollback, migration, monitoring, and recovery handled?

## Local, self-hosted, and user-controlled deployment

- Which local or self-hosted environments are relevant?
- Which operating systems, hardware profiles, and runtimes should be supported?
- Which components require network access or external services?
- Can application code and data remain on user-controlled infrastructure even when some model services are remote?
- What package, container, or deployment format is needed?
- How are configuration, secrets, updates, and operational responsibility handed over?

## User ownership and operational control

- Who owns generated code, data, and deployment artifacts?
- How are application export and migration to another environment supported?
- What actions require explicit user consent?
- How are production changes reviewed and approved?
- What audit information should be retained for generated and deployed changes?

## Proposed validation expectations

The product research suggested the following categories as possible checks. They are retained as proposed validation expectations, not approved requirements or evidence of existing implementation.

1. Natural-language requirements should be summarized with assumptions and unresolved questions visible before generation.
2. Generated code and configuration should be inspectable and exportable by the user.
3. Iterative changes should identify affected artifacts and preserve a reviewable history.
4. Data access, secrets, external integrations, and security-sensitive settings should be visible and subject to user approval.
5. Generated applications should be tested against representative functional and failure cases before release.
6. Deployment preparation should identify infrastructure requirements and all external-service dependencies.
7. Local or self-hosted claims should be limited to components whose execution and network requirements have been verified.
8. Users should retain control over source code, data, credentials, deployment targets, and release approval.

## Evidence required before claims are made

Do not claim application-generation accuracy, security, vulnerability-free output, production readiness, full local execution, compatibility, reduced development time, or deployment reliability without evidence appropriate to the exact application type, runtime, target environment, and evaluation method.

Useful evidence may eventually include representative application requirements, generated repositories, code-review cases, data and integration scenarios, security tests, iterative-change histories, local/self-hosted deployment exercises, external dependency inventories, and feedback from intended users. The exact evidence set, sample scope, and pass criteria have not been selected.

## Decisions intentionally left open

No architecture or implementation decision is established by this document. It does not choose agent/workflow topology, programming languages, frameworks, models, inference providers, runtimes, databases, schema systems, integration catalogs, code-generation methods, test frameworks, package formats, container strategy, deployment platforms, or release processes.

Those decisions should follow validated user workflows, inspectability and ownership requirements, security review, verified local/self-hosted capability, and measurable evidence criteria rather than being inferred from this discovery note.
