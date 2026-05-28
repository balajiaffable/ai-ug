# Forge Implementation Prompt (Reference)

You are implementing Forge using a 2-repo model with enterprise-safe deployment controls.

## Objective
Build a leadership-demo-ready Forge platform that converts OpenAPI/OData APIs into MCP servers, supports local sandbox testing, and deploys to AWS using GitOps controls.

## Non-Negotiable Architecture Decisions
1. Use 2 repositories:
- forge-ui (React + TypeScript)
- forge-lambda-services (Node.js + TypeScript, Lambda-ready)
2. Use GitOps deployment model.
- Deploy click creates a deployment request/manifest, not ad-hoc infra code.
- GitHub Actions executes deployment using prebuilt CDK constructs.
3. Support cross-account deployment.
- UI account can be separate from API/runtime accounts.
- Use role assumption into target accounts.
4. Enforce governance.
- RBAC, environment allowlist, CHG approval for prod, auditable actions.

## Implementation Scope

### Repo 1: forge-ui
Implement:
1. Pages
- Dashboard
- Conversion Wizard
- MCP Servers
- Deployment and Promotion
- Audit Trail Explorer
- Trace and Logs View
- MCP Action Policy (DO and DON'T)
- Settings
2. Runtime modes
- sandbox: UI-only mocked flows
- integrated: UI + local lambda services
- real-data: UI + real MCP with secure token path
3. Deploy experience
- Deploy button creates deployment request payload
- Show validation status, approval status, workflow status
4. Security UX
- Never persist raw token to localStorage/sessionStorage
- Mask sensitive values in UI

### Repo 2: forge-lambda-services
Implement:
1. Lambda-per-folder structure
- lambdas/auth
- lambdas/conversion
- lambdas/mcp-servers
- lambdas/deployment
- lambdas/audit-trail
- lambdas/logs-traces
- lambdas/metrics
- lambdas/mcp-action-policy
2. Shared layers
- services/core
- services/governance
- services/observability
- services/integrations
- shared/contracts, schemas, errors, utils
3. Local adapter
- local-server for running handlers locally
4. API behavior
- standardized response envelope
- strict schema validation
- structured logs with trace id

## AWS Deployment Strategy (Best Option)

### Use prebuilt CDK constructs + GitHub Actions
Do not generate arbitrary CDK per deploy click.

Deploy flow:
1. User clicks Deploy in UI.
2. API validates RBAC/policy/CHG prerequisites.
3. API creates deployment manifest (json) and commit/PR in infra config path.
4. GitHub Actions starts.
5. Workflow assumes target account deploy role.
6. Run cdk synth and cdk deploy for selected env/account.
7. Run smoke tests.
8. Publish status/events back to audit trail and UI timeline.

### Cross-account IAM
1. CI identity in tooling/source account.
2. AssumeRole into target deploy account(s).
3. Least-privilege per environment.
4. Prod role restricted and approval-gated.

## Token Handling for Real MCP Testing
1. Store real test token in forge-lambda-services/.env.local only (gitignored).
2. Suggested env keys:
- MCP_TEST_AUTH_TYPE=bearer
- MCP_TEST_TOKEN=<value>
- MCP_TEST_API_KEY=<optional>
3. UI stores only mode/base URL in forge-ui/.env.local.
4. Never hardcode token in source or logs.
5. Mask token in responses/logs.

## MCP Action Policy (DO and DON'T)
Implement end-to-end:
1. Admin CRUD for DO and DON'T rules.
2. Rule scope: domain, server, environment, tool.
3. Severity: info, warning, block.
4. Evaluation endpoint and pre-deploy checks.
5. Warning override with reason and audit entry.
6. Block stops publish/deploy.

## Existing MCP Server Detection (Duplicate Guard)
Maintain duplicate detection so the platform warns when an MCP server already exists for the same API.

Implement:
1. Backend uniqueness check before create/publish using composite key:
- upstreamBaseUrl + normalizedApiSpecId + domain + environment
2. Compute and store a spec fingerprint (hash) for OpenAPI/OData-derived definition.
3. If matching active server exists:
- return conflict status with existing server metadata
- include warning code: MCP_SERVER_ALREADY_EXISTS
4. UI behavior in conversion wizard:
- show non-dismissable warning banner with existing server name/environment
- provide actions: View Existing Server, Clone as New Version, Cancel
5. Allow override only for authorized role (Admin/MCP Publisher) and require reason.
6. Record all duplicate warnings and overrides in audit trail.
7. Prevent accidental duplicate prod deployment when existing prod server is active.

## End-to-End Validation Requirements
Run and document these:
1. Auth + role mapping works.
2. API-to-MCP conversion succeeds for valid spec.
3. Policy enforcement blocks unauthorized actions.
4. Non-prod deployment flow succeeds.
5. Prod blocked without CHG approval.
6. Real-data mode works with secure token.
7. Trace/log/audit data is queryable.
8. Sandbox mode runs without backend.
9. Lint, typecheck, unit tests, integration tests pass.

## Deliverables
1. Working forge-ui repo.
2. Working forge-lambda-services repo.
3. Local run instructions for sandbox/integrated/real-data.
4. GitHub Actions workflows for CI and deployment promotion.
5. CDK-based deploy pipeline using role assumption.
6. Demo script for leadership walkthrough.

## Definition of Done
All required screens, APIs, policy controls, token safety, deployment gates, and validation checks are implemented and documented, with no hardcoded secrets and with reproducible local setup.

## Additional Technical Functionalities to Include

### 1) Reliability and Safe Deployments
1. Idempotency keys for deploy/publish APIs to prevent duplicate execution on retries.
2. Deployment locking per domain/server/environment to avoid parallel conflicting releases.
3. Automated rollback path for failed deploy and failed smoke checks.
4. Drift detection between expected manifest state and deployed AWS resources.

### 2) Versioning and Compatibility
1. MCP server semantic versioning strategy (major/minor/patch).
2. Tool contract versioning with backward compatibility checks.
3. Deprecation workflow with warning windows before removal.

### 3) Security Hardening
1. Replace runtime local env token usage in cloud with AWS Secrets Manager or Parameter Store.
2. Add encryption key rotation policy and secret access audit requirements.
3. Add API rate limits and per-server quotas to prevent abuse.
4. Add WAF and IP restriction options for exposed endpoints.

### 4) Resilience and Upstream Protection
1. Explicit timeout, retry, and circuit-breaker policy for upstream OData/API calls.
2. Graceful degradation and fallback behavior when upstream is unavailable.
3. Dead-letter handling for async events and failed pipeline callbacks.

### 5) Data and Lifecycle Management
1. Define persistence store strategy for production (not only local file/env assumptions).
2. Add schema migration/version management for policy, audit, and metadata stores.
3. Add backup/restore and retention policy for audit and trace data.

### 6) Observability and Operations
1. Health, readiness, and dependency status endpoints.
2. SLO definitions (availability, latency, error budget) and alert thresholds.
3. Correlation IDs across UI request, API request, deploy workflow, and runtime call.
4. Runbooks for top failure scenarios (token expired, CHG denied, deploy failed, upstream timeout).

### 7) CI/CD and Supply Chain Security
1. Add SAST, dependency vulnerability scan, and secret scan in both repos.
2. Add artifact signing/provenance and SBOM generation.
3. Add branch protection and required checks for production deployment manifests.

### 8) Cost and Governance Visibility
1. Mandatory AWS tagging strategy by app/domain/environment/owner/cost-center.
2. Cost guardrails and budget alarms per target account/environment.

### 9) Demo and UAT Enhancements
1. Scripted demo data reset command for repeatable leadership demos.
2. One-click synthetic transaction generator for trace/log dashboard showcase.
