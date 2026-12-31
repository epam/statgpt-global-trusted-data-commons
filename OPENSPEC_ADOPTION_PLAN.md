# OpenSpec Adoption Plan — `statgpt-global-trusted-data-commons`

Status: temporary draft for discussion. This is not a current system specification and does not claim that the behaviors listed below have already been verified against the code.

## Goal

Introduce OpenSpec for the Global Trusted Data Commons (GTDC) client frontend. Capture its routes, client-specific UX, composition of shared libraries, integration adapters, and portal configuration. GTDC is a frontend application; DIAL and SDMX are external systems it interacts with.

Specs here should describe application responsibilities and behavior visible to users and through interfaces implemented in this application. Behavior inside imported packages should not be restated as though it were implemented by GTDC.

## Principles

- Maintain a separate OpenSpec configuration, capability specs, and archive in this repository because it has its own codebase, deployable image, and release cycle.
- GTDC owns requirements for client-specific presentation and integration; the shared-library repository owns requirements for reusable components.
- For an end-to-end flow, connect the two sides: GTDC describes data/prop handoff, configuration, and application behavior; the library spec describes the component's public contract.
- Specify behavior verified in current code. Use older product documents and draft architecture plans to identify questions, not as proof of implementation.
- Do not put secrets, real client data, tokens, or confidential deployment configuration in public specs.

### Mandatory documentation-scope rule for every agent run

Before creating or updating documentation, every agent must inspect this repository's source, tests, configuration, and explicitly stated goals. Document only behavior implemented in this repository and goals assigned to it. Do not infer requirements from, cite, or describe downstream consumers, other projects, deployments, or external use cases. For external services or imported packages, document only the request/response or package boundary that the current code implements; do not make claims about their internals or how they are used elsewhere. If the requested documentation depends on facts outside this scope, mark them as unknown and ask for direction instead of filling the gap with assumptions.

## Phases

### 0. Inventory the application and external boundaries

1. Reconcile the current Next.js App Router structure, routes, server/client components, route handlers, providers, and wrappers with source and tests.
2. Map the main integration points: auth/proxy, DIAL API and streaming, SDMX API, conversations, datasets/metadata/constraints, files/attachments, sharing/downloads, deployment configuration, and feature flags.
3. For each flow, create a map: user entry point → route/component → app adapter or route handler → `@epam/statgpt-*` library → external contract → errors/tests.
4. Record the versions of published libraries on which behavior depends. Where a behavior depends on a package release, cite the verified version or release boundary instead of assuming both repositories move in lockstep.

### 1. Establish the OpenSpec foundation

1. Add a repository-specific `openspec/config.yaml` describing GTDC, its stack, key application paths, external APIs, and safe verification commands.
2. Agree on requirement/scenario conventions, links to library capabilities, and rules for cross-repository changes.
3. Review the current `README.md` and agent instructions, including the existing `AGENTS.md`; integrate OpenSpec rules without overwriting existing or uncommitted instructions.
4. Confirm the current OpenSpec CLI version and supported validation commands before documenting them in instructions or CI.

### 2. Cross-repository pilot: message submission and streaming

Use this pilot to validate the ownership boundary between GTDC and the shared libraries.

1. In GTDC, document the verified path from the conversation page and `ConversationViewWrapper`, through the app-level `/api/chat` route, to the external DIAL API and back.
2. Specify only GTDC responsibilities: request configuration, stream transformation/forwarding, loading and error states, cancellation/completion, and app-state updates, to the extent these are confirmed by the implementation.
3. Link the scenarios to the relevant library capabilities in `statgpt-portal-frontend`; do not copy the shared component's rendering requirements.
4. Map scenarios to unit/integration tests. Add missing checks only as a separately agreed task.

### 3. Cover other application-specific behavior

Expand coverage by risk and user flow, not by documenting every file:

1. locale/routing, sign-in and protected pages, session/federated logout;
2. server-side loading of deployment configuration and dataset metadata, plus provider composition;
3. SDMX/DIAL proxy route handlers, errors, and streaming response transformation;
4. wiring shared-library filters to client configuration and feature flags;
5. app-specific UI/text overrides, client design, and branding;
6. sharing, downloads, and client-specific pages/states where they differ from library behavior.

Specify DIAL and SDMX only at the boundary relevant to the client request/response and error behavior. Do not describe the internal implementation of external services as GTDC behavior.

### 4. Maintain current specs and cross-repository boundaries

1. When GTDC behavior changes, update the delta spec in the same change; after implementation, archive it and merge the requirement changes into the main spec.
2. For shared-component changes, link to the capability in `statgpt-portal-frontend`; do not keep a duplicate full specification in GTDC.
3. Start with a review checklist and OpenSpec validation. Consider source-link checks and impact analysis as advisory first, then decide whether they should block changes.
4. Keep specs aligned with e2e/unit tests, the application README, and deployment/environment docs. Use supported env examples from current files and code, not outdated onboarding notes.

## Source material and caveats

- `StatGPT/documentation/statgpt_repositories_index.md` confirms GTDC's role as a client portal built on the shared libraries; it is a useful starting point for ownership boundaries.
- The current GTDC `AGENTS.md` and `README.md` describe page flow, provider tree, route handlers, auth, and API boundaries. Use them as navigation aids, then verify requirements against implementation and tests.
- The internal GTDC onboarding document contains old Nx project names and tool versions. Do not copy commands or settings without checking current `package.json`, workflows, and source.
- `StatGPT/documentation/statgpt/mcp_apps/implementation_plan/` is a detailed example of splitting contracts across repositories, but it is marked as a draft. Treat it as an analysis example, not as current GTDC functionality.
- Documents about dataset versioning, harmonization, and transactionality include proposals, some owned by the backend/admin application. Include only verified GTDC UI responsibilities, such as displaying a status or error, when implemented.
- This repository is public. Do not add credentials, real secret environment values, client queries, or contents of confidential configurations.

## Adoption exit criteria

- GTDC has its own OpenSpec configuration and agent instructions that respect the project's existing rules.
- The pilot message/streaming flow has current requirements, testable scenarios, source/test references, and explicit boundaries with shared libraries.
- Cross-repository capabilities do not duplicate full package specs; links point to the correct behavior owner.
- Outdated internal instructions have not become the source of new, incorrect requirements or commands.
- Future changes can follow the agreed delta spec → implementation → verification → archive workflow.
