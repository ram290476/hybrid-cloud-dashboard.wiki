# Identity and Auth

## Design

- **One identity provider for all clouds: Amazon Cognito.** Auth is shared, not per cloud (Architecture v2 section 15.1). The frontend signs users in with the Cognito hosted UI (authorization code + PKCE, public SPA client) and sends the access token as `Authorization: Bearer <JWT>`.
- **Every backend validates the JWT itself**: issuer, audience, expiry, and signature against the Cognito JWKS, then reads the user id from `sub`. No server-side sessions and no sticky sessions.
- **Preferences are keyed by `sub`** in every cloud (see [[Data Storage and Sync]]).
- **Backend protection:** provider URLs (`*.run.app`, `*.azurewebsites.net`, tunnel hostnames) are public, so each backend also requires an `x-facade-key` header whose value is held in that cloud's secret store and rotated. Direct calls without it get 403. Cloud-native caller auth (Cloud Run IAM invoker, Entra tokens) is a later research item.
- **Decision D-2:** a new, dedicated AWS account on the Free plan (not the investor-dashboard account). Recommended: a new Cognito user pool in that account rather than cross-account use of the old pool. The account is not created yet.
- Every frontend hostname must be added to the Cognito app client's callback and logout URLs and to the CORS allow-list (see [[Frontend Hosting per Cloud]]).

```mermaid
sequenceDiagram
  participant B as Browser (frontend copy)
  participant C as Cognito hosted UI
  participant F as Facade
  participant K as Backend (any cloud)
  B->>C: Sign in (code + PKCE)
  C-->>B: ID / access token (JWT)
  B->>F: GET /api/v1/prefs, Authorization: Bearer JWT
  F->>K: same request + x-facade-key
  K->>K: check x-facade-key, validate JWT (iss, aud, exp, JWKS), read sub
  K-->>F: 200 + identity headers
  F-->>B: 200
```

## In the code (PR #1)

| Piece | Status | Where |
| --- | --- | --- |
| Cognito user pool `hcd` and SPA client `hcd-spa` (code flow, scopes `openid` `email`, no client secret) | Terraform, validate-only | [`infra/terraform/aws/main.tf`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/infra/terraform/aws/main.tf) |
| Cognito JWKS validation in backends | **Stubbed.** `AUTH_MODE=cognito` (anything other than `dev`) returns 401 "cognito validation needs COGNITO_ISSUER" in all three backends | Go [`server.go`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/backends/go-gcp/internal/api/server.go), Python [`main.py`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/backends/python-aws/src/dashboard_api/main.py), .NET [`Program.cs`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/backends/dotnet-azure/Program.cs) |
| Dev issuer (stand-in for Cognito) | Working. HS256 HMAC JWT; defaults `DEV_JWT_SECRET`, issuer `http://localhost/dev-auth`, audience `hcd-local`; checks signature, `iss`, `aud`, `exp`, and that `sub` is present | Go [`libs/devjwt`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/libs/devjwt), Python [`auth.py`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/backends/python-aws/src/dashboard_api/auth.py), .NET [`Auth.cs`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/backends/dotnet-azure/Auth.cs) |
| `x-facade-key` | Working when `FACADE_KEY` is set: backends return 403 without it; the facade adds it to probes and proxied requests | backends + [`facade/proxy/server.go`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/facade/proxy/server.go) |
| Facade token injection | `DEV_INJECT_TOKEN=1` makes the facade mint a one-hour dev token (`sub` = `local-user`) when a request has no `Authorization` header. Dev only | [`facade/proxy/server.go`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/facade/proxy/server.go) |
| Frontend config | `cognitoDomain`, `clientId`, `callbackUrl`, `logoutUrl`, `apiBaseUrl` placeholders | [`frontend/config.example.json`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/frontend/config.example.json) |
| CORS | Backends send `access-control-allow-origin: *` and allow `authorization, content-type, x-facade-key, x-request-id, traceparent`. The per-hostname allow-list is planned | backends |

Unauthenticated endpoints: `/healthz`, `/readyz`, `/version`. Everything under `/api/v1` requires a bearer token (`bearerAuth` in [`contract/openapi.yaml`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/contract/openapi.yaml)).

## Not to forget before going live

- Replace the dev secret path entirely: production sets `AUTH_MODE=cognito` and `COGNITO_ISSUER`, and `DEV_INJECT_TOKEN` must never be set on the cloud facade.
- Do not reuse account `308639168050`; every account id in the repo is a placeholder.
- Store each `FACADE_KEY` in Secret Manager, Key Vault, and SSM/Secrets Manager respectively.
