# Forge Idea

## Idea Description
Forge is a self-service portal that converts REST or OData APIs into deployable MCP servers. A user uploads an OpenAPI/Swagger definition, selects the operations to expose, configures authentication, and publishes a hosted MCP endpoint.

The platform should support deployment targets such as AWS Lambda or AWS Fargate, with API Gateway or ALB integration based on workload needs. Forge also provides end-to-end observability with logs, transaction traceability, and SLA-aware performance insights.

## Core Features Present
- OpenAPI/Swagger import (JSON or YAML)
- Endpoint-to-tool mapping for MCP
- Domain and server organization (multi-domain setup)
- Auth modes: API key, bearer token, OAuth 2.0, or no auth
- Hosted MCP server URL generation
- Secure secret handling (encryption and token safety)
- 7-hop transaction tracing for each MCP tool call
- Logs explorer with time-based query support
- Metrics dashboard (P50/P95/P99 latency, SLA status)
- SLA threshold configuration and breach alerts
- Deployment profile support for Lambda/Fargate with API Gateway/ALB

## Onboarding Flow
1. Admin account setup and workspace initialization.
2. Create or select a domain.
3. Upload API specification file.
4. Validate and preview detected endpoints.
5. Select endpoints to publish as MCP tools.
6. Configure authentication and upstream base URL.
7. Set SLA thresholds and rate limits.
8. Choose deployment target (Lambda or Fargate) and ingress option (API Gateway or ALB).
9. Review configuration summary and publish.
10. Verify MCP health, run test calls, and inspect initial traces/logs.

## Input Request To Be Provided By User
Collect the following during onboarding:
- Project name and environment (dev/test/prod)
- Domain name (example: member-eligibility)
- Server name (example: member-eligibility-search)
- Upstream API base URL
- OpenAPI/Swagger file upload
- Authentication type for upstream API
- Credentials or token details (handled securely)
- Selected endpoints/operations to expose as MCP tools
- Timeout, retry, and rate-limit preferences
- SLA targets (warning and error thresholds)
- Deployment target (Lambda/Fargate)
- Ingress choice (API Gateway/ALB)
- Notification preferences for alerts

## Expected Outcome
After onboarding, the user receives:
- A live MCP server endpoint
- Tool catalog generated from selected API operations
- Authentication-ready access configuration
- Real-time logs and traceability view
- Baseline SLA and latency monitoring dashboards
