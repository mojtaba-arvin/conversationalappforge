# Product scope

## Product boundary

ConversationalAppForge is intended to turn natural-language requirements into working applications and enable iterative changes to code, data behavior, security, and deployment on user-controlled infrastructure.

The product focus is application creation and iteration through conversation. It is not merely a code-completion interface, a hosted demo generator, or an authorization to deploy changes to production without user review.

## Capability areas in the product concept

| Area | Intended purpose | Documentation status |
|---|---|---|
| Natural-language requirements | Capture application goals, workflows, constraints, and intended users through conversation. | Part of the stated concept; requirement structure and interaction remain open. |
| Application generation | Turn an agreed description into an initial working application. | Part of the stated concept; app categories and technology choices remain open. |
| Code iteration | Modify and refine generated code through further conversational requests. | Part of the stated concept; review, history, and rollback remain open. |
| Data behavior | Evolve application data handling and related configuration. | Part of the stated concept; storage and schema choices remain open. |
| Security changes | Support review and iteration of security-related application behavior. | Part of the stated concept; no security guarantee is established. |
| Validation | Help users inspect and test an application before release. | Intended capability; acceptance criteria and checks remain open. |
| Deployment preparation | Prepare applications for local, self-hosted, or otherwise user-controlled infrastructure. | Part of the stated concept; fully local execution and target support are unverified. |
| Ongoing maintenance | Continue changing code, data, security, and operational configuration as needs evolve. | Intended capability; operational responsibility and update lifecycle remain open. |

## Product-level expectations

Future outputs should:
- keep generated requirements and assumptions inspectable;
- make generated code and consequential changes reviewable;
- identify data sources, access requirements, and relevant configuration;
- expose security-sensitive settings and external dependencies;
- distinguish generated output from validated behavior;
- surface tests, failures, and known limitations; and
- make deployment prerequisites and external-service dependencies visible.

These are product expectations to validate, not measured properties or existing implementation guarantees.

## User authority and ownership boundary

Users retain responsibility for approving requirements, source-code changes, data access, credentials, security posture, deployment target, and production release.

The product should not silently grant itself access to user systems, disclose secrets, publish private data, or deploy consequential changes without explicit authorization.

## Non-goals and boundaries

- **Not guaranteed production software.** Generated applications require inspection, testing, and appropriate review.
- **Not secure by assertion.** Generated code and configuration are not automatically certified or vulnerability-free.
- **Not fully local by default.** Some models or supporting services may require external processing; fully local execution is not established.
- **Not a code-only assistant.** The product concept includes data, security, validation, and deployment, not just code snippets.
- **Not autonomous production deployment.** Users control deployment targets and release approval.
- **Not an external service marketplace.** No provider, integration catalog, or third-party service selection is established.
- **Not a proven deployed product.** This documentation does not establish implementation, user adoption, supported runtimes, or production reliability.

## Scope still to be resolved

Initial user segments and skill levels; supported application types; requirement clarification workflow; supported languages and frameworks; model and inference location; code review and versioning; data storage and integrations; authentication and secrets; test and security validation; local/self-hosted deployment targets; external-service dependencies; operating-system and hardware support; and measurable evaluation criteria remain open.

## Relationship to implementation

This document describes only the product-level scope currently supported by the concept. It intentionally does not prescribe agent/workflow architecture, model providers, code-generation frameworks, programming languages, runtimes, databases, data schemas, APIs, container strategy, deployment topology, or release automation.
