# Forge Project Build Prompt

Build a production-ready project called Forge that converts OpenAPI/Swagger APIs into MCP servers, with strict governance, SSO-based RBAC, CHG-gated production promotion, and full audit trail analytics.

## Tech Stack Requirements
1. UI must be React JS with TypeScript.
2. Backend must be Node.js with TypeScript.
3. Backend must be Lambda-ready for AWS deployment.
4. Default runtime mode must be local development server for easy testing.
5. Include Docker support for local full-stack run.
6. Include GitHub Actions CI/CD with protected production promotion flow.
7. Structure delivery as 2 repositories: one for UI and one for Lambda/API services.
8. Provide a UI Sandbox Build mode for frontend-only testing.

## Architecture Requirements
Follow clean architecture with reusable layers and strict separation of concerns.

### Suggested Layers
1. Experience Layer
React pages, components, routing, state, form validation, charts.
2. Admin and Governance Layer
SSO login flow, RBAC policies, role mapping, environment allowlist, CHG gating.
3. MCP Core Layer
OpenAPI ingestion, endpoint discovery, tool mapping, MCP server config generation.
4. Deployment Orchestration Layer
Deploy target selection (Local, Lambda, Fargate-ready interface), promotion workflow, environment controls.
5. Observability and Audit Layer
Audit events, logs, trace timeline, metrics aggregation, export support.
6. Integration Layer
SSO provider adapter, GitHub Actions adapter, CHG system adapter, SIEM adapter.
7. Shared Foundation Layer
Types, DTOs, config, errors, utilities, validation schemas, constants.

## Domain Capabilities
1. API-to-MCP conversion pipeline
Upload spec, parse, discover endpoints, map to MCP tools, validate, publish.
2. Governance controls
Only authorized roles can convert or deploy.
Not all servers can deploy to all environments.
Production requires approved CHG and approved deployer role.
3. SSO and RBAC
Support SAML or OIDC compatible provider integration points.
Map groups to roles:
Viewer, API Integrator, MCP Publisher, Release Manager, Approver, Prod Deployer, Admin.
4. Deployment model
Default local mode for testing.
Lambda-ready packaging and handler support.
Keep abstraction to support Fargate later.
5. Audit and analytics
Track who did what and when for conversion and deployment.
Provide conversion timeline and step status:
uploaded, parsed, validated, mapped, auth configured, policy checked, deployed.
Provide filters by date, domain, server, user, environment, status, trace id.
6. Trace and log support
Include trace id propagation and structured logs.
Expose APIs for logs, metrics, and audit trail fetch.
7. GitHub Actions flow
Non-prod can be automated with policy checks.
Production promotion requires CHG validation + approver gate + restricted runner.

## UI Requirement: MCP Action Guidance (DOs and DON'Ts)
Add a dedicated UI capability to define and enforce MCP usage guidance.

### MCP Action Policy UI
1. Provide a page named MCP Action Policy.
2. Allow Admin users to manage action rules as DO and DON'T lists.
3. Scope rules by domain, server, environment, and tool.
4. Include severity levels: info, warning, block.
5. Allow examples for each rule (approved prompt patterns and blocked prompt patterns).
6. Support versioning and effective date for rules.
7. Show who changed each rule with timestamp (audit trail).

### Runtime and UX Behavior
1. In conversion wizard and server detail pages, show applicable DO and DON'T guidance.
2. Before publish/deploy, run rule checks and show violations.
3. If severity is block, prevent publish/deploy.
4. If severity is warning, allow override only for authorized roles and capture reason.
5. Add a quick policy panel in tool testing UI so users can see allowed and restricted actions.

### API Contracts for MCP Action Policies
1. Create, update, delete, list policy rules.
2. Evaluate action against policy rules.
3. Return structured violations with severity and remediation hints.
4. Store and query policy audit events.

## Project Structure Expectations
Use a 2-repo model while keeping clean modular folder boundaries.

### Repo 1: forge-ui (React UI)
1. src/app
Routes, layouts, page containers.
2. src/features
Feature modules: dashboard, conversion wizard, deployment, audit trail, policy management.
3. src/components
Reusable UI components and design primitives.
4. src/lib
API clients, auth helpers, utilities.
5. src/state
State management and query hooks.
6. tests
Unit and integration tests.
7. .github/workflows
UI CI pipeline.

### Repo 2: forge-lambda-services (Node.js/TS)
1. services/core
MCP conversion core and domain services.
2. services/governance
RBAC, policy engine, CHG gating, environment checks.
3. services/observability
Audit, logs, trace, metrics aggregation.
4. shared
Common DTOs, schemas, utilities, error contracts.
5. lambdas/<function-name>
One folder per Lambda function with handler, service wiring, and tests.
6. local-server
Express/Fastify adapter to run Lambda handlers locally.
7. infra/github-actions
CI/CD workflows for non-prod deploy and prod promotion gates.

## UI Screens Required
1. Dashboard
KPIs, conversion stats, success/failure ratio, environment split.
2. Conversion Wizard
Upload spec, choose endpoints, map tools, validate, publish.
3. MCP Servers
List, details, env eligibility, deployment status.
4. Deployment and Promotion
Run non-prod deployment, submit prod CHG request, approval status.
5. Audit Trail Explorer
Searchable event logs with filters and export.
6. Trace and Logs View
Per trace timeline and step-level diagnostics.
7. MCP Action Policy
DO and DON'T rule management, severity, scope, and history.
8. Settings
SSO config placeholders, role mapping, policy settings, SLA thresholds.

## API Endpoints Required (Minimum)
1. auth and profile
2. roles and policy evaluation
3. conversion lifecycle actions
4. mcp server registry
5. deployment and promotion actions
6. audit trail query
7. logs and traces query
8. metrics query
9. mcp action policy CRUD and evaluation

## Engineering Standards
1. Type-safe contracts end-to-end.
2. DTO validation using schema library.
3. Feature folder organization and reusable component library.
4. No business logic inside controllers or UI components.
5. Clear error handling and standardized response envelope.
6. Unit tests for core use cases and policy engine.
7. Integration tests for conversion and deployment workflows.
8. Linting, formatting, and strict TypeScript config.
9. Readme with local setup and deployment notes.

## Local-First Behavior
1. Local mode must run with one command.
2. Provide seeded demo data for domains, servers, policies, and audit events.
3. Use mock adapters for SSO, CHG, and GitHub integration by default.
4. Keep production adapters behind interfaces.
5. Support local integration between the UI repo and Lambda repo via configurable API base URL.

## UI Sandbox Build (Frontend-Only Testing)
1. Add a UI Sandbox mode that runs without backend dependency.
2. Sandbox mode must use local mock services for auth, conversion preview, deployment simulation, audit trails, traces, and MCP action policies.
3. Add a clear environment toggle:
	- sandbox (UI-only mock)
	- integrated (UI + local Lambda services)
	- real-data (UI + real MCP source with secure token)
4. Show a visible Sandbox badge/banner in UI when sandbox mode is active.
5. Disable real deployment actions in sandbox mode and simulate outcomes.
6. Keep the same screen flows and API contracts in sandbox mode so UX testing mirrors real behavior.
7. Add sample mock datasets for domains, servers, tools, traces, and policy violations.
8. Add a single command to start sandbox UI (example: npm run dev:sandbox).

## Demo Mode with Real Data (Leadership Demo)
1. Add a Demo Mode toggle to run realistic end-to-end scenarios for leadership walkthroughs.
2. Demo Mode must support real upstream data from MCP servers converted from OData APIs.
3. Support secure runtime token input for MCP testing (token entered at runtime, not stored in source code).
4. Token must be read from environment variables or secret manager for local/API calls.
5. Never log full token values; mask all sensitive secrets in logs and UI.
6. Allow switching between mock dataset and real MCP data source without code changes.
7. Add a preconfigured demo script/flow that showcases conversion, policy checks, deployment decision, logs, traces, and audit trail.

### Secure Token Handling Requirements
1. Do not hardcode tokens in frontend or backend files.
2. Use secure headers for MCP calls (Authorization Bearer or X-API-Key based on server configuration).
3. Store local demo secrets in ignored env files only.
4. Add token rotation support via config reload or restart-safe mechanism.
5. Add explicit error messaging for expired/invalid token scenarios.

### Where to Store Token for Testing
Use backend-owned env files for real MCP tokens. Do not store real tokens in UI source.

1. In forge-lambda-services (preferred for real token)
- File: .env.local (gitignored)
- Variable examples:
	- MCP_TEST_AUTH_TYPE=bearer
	- MCP_TEST_TOKEN=<your_real_token_here>
	- MCP_TEST_API_KEY=<optional_if_using_x_api_key>

2. In forge-ui (no raw token storage)
- File: .env.local (gitignored)
- Variable examples:
	- VITE_API_BASE_URL=http://localhost:3001
	- VITE_APP_MODE=sandbox|integrated|real-data
- Note: UI may accept runtime token input for temporary session testing, but must not persist raw token to localStorage/sessionStorage or source files.

3. Optional secret manager mapping (for cloud)
- Use AWS Secrets Manager or SSM Parameter Store and map to runtime env vars in Lambda.

4. Git safety
- Add .env.local, .env.*.local, and secrets files to .gitignore in both repos.
- Provide .env.example with placeholder values only.

## Expected Deliverables
1. Working 2-repo scaffold:
	- forge-ui
	- forge-lambda-services
2. Functional local environment with both repos connected.
3. Lambda-ready backend packaging with one-folder-per-function structure.
4. Initial UI pages wired to backend APIs from the Lambda repo.
5. GitHub Actions workflows with environment gate stubs.
6. Sample audit trail and conversion analytics dashboard.
7. MCP Action Policy UI with DO and DON'T rule enforcement.
8. Documentation for architecture and extension guidelines.
9. Leadership-ready demo flow using real MCP data with secure token-based testing.
10. UI Sandbox build for frontend-only testing with realistic mocked flows.

## Acceptance Criteria
1. User can log in via mock SSO and receive role-based access.
2. Authorized user can complete API-to-MCP conversion.
3. Unauthorized user is blocked from restricted actions.
4. Deployment to non-prod works in local simulation.
5. Production promotion is blocked without approved CHG.
6. Audit trail shows full lifecycle actions.
7. Logs and trace views are queryable and filterable.
8. MCP Action Policy rules are visible, enforceable, and auditable.
9. Codebase is clean, reusable, and easy to extend.
10. Demo Mode can run with real MCP data and secure runtime token input.
11. Sensitive credentials are never exposed in UI, logs, or source control.
12. UI Sandbox mode runs independently and supports full UI journey testing without backend.

## Complete End-to-End Validation (Mandatory)
Run and document these validations for sandbox, integrated local, and real-data demo modes.

### A. Functional E2E Validation
1. Login via SSO mock and role assignment works.
2. Upload OpenAPI/OData-derived spec and complete MCP conversion.
3. MCP server appears in server registry with expected tools.
4. Policy engine enforces DO/DON'T and role restrictions.
5. Non-prod deployment simulation succeeds.
6. Prod promotion is blocked without CHG approval.
7. With approved CHG path, prod promotion flow can be simulated successfully.

### B. Real MCP Data Validation
1. Configure MCP token via backend .env.local.
2. Execute test MCP tool call against converted OData-backed server.
3. Validate response payload contains real upstream data.
4. Validate masked token handling in logs and UI.
5. Validate expired/invalid token handling path.

### C. Observability and Audit Validation
1. Trace ID is generated and propagated across request lifecycle.
2. 7-hop trace details are queryable in trace/log screen.
3. Audit trail records conversion, approval, deploy, and policy override events.
4. Analytics dashboard reflects conversion counts, errors, and statuses.

### D. Quality Gate Validation
1. Unit tests pass.
2. Integration tests pass.
3. E2E tests pass for critical user journeys.
4. Lint, type-check, and build pass in both repos.
5. Security checks pass with no secret leakage findings.

## Repo Structures (Final)

### forge-ui
```text
forge-ui/
	src/
		app/
			routes/
			layouts/
			providers/
		features/
			dashboard/
			conversion-wizard/
			mcp-servers/
			deployment-promotion/
			audit-trail/
			traces-logs/
			mcp-action-policy/
			settings/
		components/
			ui/
			charts/
			layout/
		lib/
			api-client/
			auth/
			utils/
		state/
			queries/
			stores/
		types/
	public/
	tests/
		unit/
		integration/
	.github/
		workflows/
			ci.yml
	package.json
	tsconfig.json
	README.md
```

### forge-lambda-services
```text
forge-lambda-services/
	lambdas/
		auth/
			handler.ts
			route.ts
			service.ts
			schema.ts
			test/
		conversion/
			handler.ts
			route.ts
			service.ts
			schema.ts
			test/
		mcp-servers/
			handler.ts
			route.ts
			service.ts
			schema.ts
			test/
		deployment/
			handler.ts
			route.ts
			service.ts
			schema.ts
			test/
		audit-trail/
			handler.ts
			route.ts
			service.ts
			schema.ts
			test/
		logs-traces/
			handler.ts
			route.ts
			service.ts
			schema.ts
			test/
		metrics/
			handler.ts
			route.ts
			service.ts
			schema.ts
			test/
		mcp-action-policy/
			handler.ts
			route.ts
			service.ts
			schema.ts
			test/
	services/
		core/
		governance/
		observability/
		integrations/
	shared/
		contracts/
		schemas/
		errors/
		utils/
	local-server/
		app.ts
		routes.ts
	infra/
		github-actions/
			ci.yml
			deploy-nonprod.yml
			promote-prod.yml
	package.json
	tsconfig.json
	README.md
```
