# Forge Enhancement Idea Document

## Problem Statement
Teams can convert and deploy APIs quickly, but governance is inconsistent across environments. Current delivery already uses GitHub Actions for REST API deployment to AWS Lambda, with restricted production access. Forge should extend this model for MCP conversion and deployment with stronger policy controls.

## Enhancement Vision
Build Forge as an enterprise self-service platform that converts REST/OData APIs to MCP servers with two clear paths:
- Local-only testing for rapid validation
- AWS deployment for controlled shared environments

The platform must enforce role-based controls for conversion and deployment, with strict production approvals using CHG gates and protected workflow behavior similar to GitHub environments.

## Identity and Access Integration (SSO)
- Forge will be integrated with enterprise SSO for authentication.
- Support SAML/OIDC-based login with central identity providers.
- User groups from SSO must map to Forge roles (Viewer, Publisher, Approver, Prod Deployer, Admin).
- Access decisions for conversion and deployment must use SSO-derived identity and group claims.
- SSO sign-in and role mapping changes must be audit logged.

## Deployment and Runtime Options

### 1. Local Testing Mode (Developer Sandbox)
- Run backend and frontend locally via workspace scripts or Docker Compose
- Upload OpenAPI/Swagger and convert to MCP in sandbox scope
- Test against mock or non-production upstream APIs
- Keep traces/logs local for debugging
- Block production credentials and production deploy actions in local mode

### 2. AWS Managed Mode (Shared + Production)
- Deploy MCP server runtime to AWS Lambda or AWS Fargate
- Use API Gateway or ALB for ingress based on workload
- Enforce environment-specific rules across dev, test, stage, prod
- Store secrets using approved secure mechanisms
- Publish centralized logs, traces, and SLA metrics

## Functional Enhancements
- OpenAPI/Swagger import and endpoint discovery
- Endpoint-to-MCP conversion with schema validation
- Multi-domain and multi-server organization model
- Auth support: API key, bearer token, OAuth 2.0, or no auth
- 7-hop transaction traceability for each MCP invocation
- SLA monitoring with warning/error thresholds
- Deployment policy engine with environment allowlist checks
- Promotion flow from non-prod to prod with gated approvals
- Analytics dashboard for conversion lifecycle and deployment visibility

## Conversion Analytics Dashboard (New)
Provide a dedicated dashboard to show all actions and system steps performed while converting APIs to MCP servers.

### Dashboard Views
- Conversion Overview: total conversions, success/failure rate, avg conversion time
- Conversion Timeline: chronological view from spec upload to publish/deploy
- Step Tracker: status by step (uploaded, parsed, validated, mapped, auth configured, policy checked, deployed)
- Error Insights: validation failures, auth config issues, policy denials, deployment failures
- Trace Explorer: link each conversion and test run to trace IDs and hop-level details
- Environment Lens: conversion/deployment breakdown by dev, test, stage, prod

### Logged Steps for MCP Conversion
Every conversion should persist structured events for audit and analytics:
- Spec upload received
- OpenAPI parsing completed
- Endpoint discovery completed
- Tool mapping completed
- Input schema validation completed
- Auth configuration validated
- SSO/RBAC policy check completed
- Environment eligibility check completed
- Conversion published as MCP server
- Deployment trigger status (queued, approved, blocked, completed)

### Analytics Filters and Exports
- Filter by date, domain, server, user, environment, status, trace ID
- Drill-down from KPI cards to event-level logs
- Export JSONL/CSV for compliance and audit reviews
- Optional webhook/event streaming for external SIEM monitoring

## Governance and Authorization Enhancements

### Conversion Control
Not every user can convert APIs into MCP servers.
- Conversion permission must be explicitly assigned
- Unauthorized users can view only
- Every conversion action must be audit logged

### Environment Deployment Control
Not every MCP server can be deployed to every environment.
- Server-level environment allowlist (for example, dev/test only)
- Domain-level restrictions for sensitive workloads
- Policy evaluation required before any deployment trigger

### Production Change Gate (CHG)
Production deployment requires special controls.
- CHG ticket is mandatory for prod promotion
- CHG status must be Approved before release
- Only authorized prod deployers can execute prod deployment
- Emergency release path must be separate, limited, and audited

## Role Model (Aligned to GitHub Workflow Style)
- Viewer: Read-only access to specs, domains, servers, logs, metrics
- API Integrator: Upload specs and configure tools in non-prod
- MCP Publisher: Convert and publish MCP servers where allowed
- Release Manager: Trigger non-prod deployments and promotions
- Approver: Approve stage/prod promotions
- Prod Deployer: Execute prod deployment only after CHG approval
- Admin: Manage policies, roles, environment protections, and exceptions

## Workflow Policy Behavior (GitHub-Like)
- Protected environments for production
- Required reviewers and approval gates before prod
- Required checks: validation, security scan, policy check, CHG check
- Restricted pipeline execution identities for prod
- Full audit trails for approvals, promotions, deployments, and rollbacks
- Dashboard-linked audit events for each conversion and release step

## CI/CD Alignment with Current State
Current approach: REST APIs are deployed from GitHub to Lambda; production pipeline access is restricted.

Forge enhancement should mirror this:
- Non-prod deploy remains automated for authorized roles
- Prod execution is restricted to specific users/groups
- Prod releases require CHG and approval completion
- Environment protections are enforced via GitHub Actions + Forge policy checks

## Enhanced Onboarding Flow
1. User signs in through enterprise SSO and receives mapped role/group access.
2. User creates/selects domain and server workspace.
3. User uploads OpenAPI/Swagger and runs compatibility validation.
4. Authorized users convert endpoints to MCP tools.
5. User configures auth, limits, retries, and SLA targets.
6. User selects local test mode or AWS deployment mode.
7. Non-prod deployments run after policy validation.
8. Prod promotion requires CHG submission and approval workflow.
9. Approved prod deployer executes release.
10. System records logs, traces, deployment events, and SLA health.

## User Input Request Checklist
- Project/application name
- SSO identity provider configuration (SAML/OIDC)
- SSO group-to-role mapping
- Target environment and promotion path
- Domain and server identifiers
- OpenAPI/Swagger definition file
- Upstream base URL and auth details
- Endpoint selection for MCP tools
- Runtime choice: Lambda or Fargate
- Ingress choice: API Gateway or ALB
- Operational settings: timeout, retry, rate limits
- SLA thresholds (warning/error)
- Environment allowlist per server
- CHG ID for production promotion
- Approver group and prod deployer group

## Minimum Policy Rules
- Rule 1: Only users with Convert permission can create MCP servers.
- Rule 2: Deployment blocked if target environment is not allowlisted.
- Rule 3: Production deployment blocked without Approved CHG.
- Rule 4: Production deployment blocked unless initiated by Prod Deployer role.
- Rule 5: All conversion and deployment actions must be auditable.

## Expected Outcome
- Faster developer feedback through local-only testing
- Controlled AWS deployment for shared environments
- Strong governance for conversion and deployment
- Production safety with CHG and role-based approvals
- Enterprise-grade auditability and traceability across the lifecycle
- Clear dashboard visibility into every conversion step and operational log


