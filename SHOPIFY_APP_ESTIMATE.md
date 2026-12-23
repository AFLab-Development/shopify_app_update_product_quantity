# Shopify Internal App: Estimate and Implementation Plan

**Prepared:** 23 December 2026  
**Status:** Planning estimate — not a fixed-price quote

## Executive summary

The recommended first version is an **internal Shopify app for the company’s own stores**, created in the Shopify Dev Dashboard and **not listed in the Shopify App Store**.

This approach is suitable only if the app and each target store belong to the **same Shopify organization**. First verify that in the Dev Dashboard. If the stores are in unrelated organizations, the proposed client-credentials approach will not cover them; distribution and authentication need to be reconsidered.

The app should provide:

- A central, authenticated **super-admin portal** for viewing and selecting connected stores.
- Per-store access controls so a request can only operate on stores that the signed-in user is permitted to manage.
- The existing inventory workflow: file upload and preview, SKU/barcode matching, quantity updates, logs, and backups.
- Secure, server-side Shopify credentials and tokens.

The existing inventory logic is a useful starting point. The major work is app authentication, user authorization, tenant separation, and production deployment—not rewriting the quantity-update rules from scratch.

## Estimate

### Development effort

| Scenario | Calendar estimate | Effort estimate |
|---|---:|---:|
| Experienced developer, working mostly full-time | **3–5 weeks** | **120–200 hours** |
| Experienced developer using OpenCode/AI effectively | **2–4 weeks** | Approximately **80–140 hours** |
| Building part-time with AI assistance | **6–10 weeks** |
| Learning backend/security concepts while building | **1–3 months part-time** |

These are planning ranges. The estimate assumes the current inventory workflow remains mostly intact, the stores are in the same Shopify organization, and the first release is for internal use only.

### One-time development cost

Indicative contractor costs, excluding VAT:

| Rate assumption | 120–200 hours |
|---|---:|
| €50/hour | **€6,000–€10,000** |
| €80/hour | **€9,600–€16,000** |
| €100/hour | **€12,000–€20,000** |

Using AI can lower the amount paid to a developer if you do more of the implementation yourself. It does not remove the need for testing, security review, deployment, or someone to make and verify technical decisions.

### Recurring and platform costs

| Item | Planning allowance | Notes |
|---|---:|---|
| Shopify access tokens | **No per-token purchase cost** | The app requests tokens; the backend must manage their expiry and renewal. |
| OpenCode | **Free** | OpenCode is open source. |
| Optional OpenCode Go | **$10/month** | Current listed price; usage limits vary by model. |
| Optional OpenCode Go Plus | **$40/month** | Current listed price; higher usage limits. |
| Other AI provider | **Provider-dependent** | A connected provider may charge by subscription or usage. Check that provider’s terms and data-retention policy. |
| Hosting, database, backups, and file storage | **Approximately €30–€150/month** | Rough budget for a modest deployment; provider and storage choices affect the actual price. |
| Shopify App Store registration | **Not included / not expected** | Relevant only if the distribution plan changes to App Store distribution. Shopify currently lists a one-time $19 USD registration fee per Partner account. |

The token figure is for the Shopify app credentials and access tokens, not for AI model usage.

## Recommended architecture

1. **One app in the Shopify Dev Dashboard** for the internal system.
2. **Install/enable it on each eligible store**, granting the minimum required Admin API scopes.
3. Keep the app’s **client secret only on the server**. Do not put it in JavaScript, the browser, source control, or AI prompts.
4. The backend requests and renews access tokens for eligible stores. Shopify documents a 24-hour expiry for the client-credentials access token.
5. Add a separate **super-admin login and roles** to the portal. Shopify’s store login is not a substitute for central authorization across stores.
6. Every API request must verify both the signed-in user and their permission for the requested store. A browser-provided store ID must never be treated as proof of authorization.

> **Important organization check:** Shopify’s client-credentials method is for stores in the app’s own Shopify organization. Owning a store or having access to it does not automatically mean it belongs to that organization.

## Implementation plan: do this first

### Phase 0 — Verify the distribution and organization assumption

**Estimate: 0.5 day (4 hours)**

- Confirm the target is an internal app, not a public App Store app.
- In the Shopify Dev Dashboard, verify that the app and every target store are in the same organization.
- List the stores, their `myshopify.com` domains, and who should be allowed to manage them.
- If any store is outside the organization, stop and revisit authentication/distribution before implementation.

**Decision gate:** proceed with the internal client-credentials design only if the organization requirement is satisfied.

### Phase 1 — Protect credentials and prepare a safe development environment

**Estimate: 1–1.5 days (6–10 hours)**

- Back up the current database, uploaded files, logs, and backups.
- Remove real Shopify credentials from files that an AI coding agent can read. Use development credentials for testing.
- Rotate credentials if they may have been shared or exposed.
- Create a development/test store and a separate test environment.
- Keep secrets in deployment environment variables or a secrets manager, not in source files.

**AI safety:** an AI coding agent may read workspace files and send relevant context to its configured model provider. Do not leave live Shopify tokens or client secrets in the workspace.

### Phase 2 — Define users, permissions, scopes, and data handling

**Estimate: 1–1.5 days (8–12 hours)**

- Decide who can sign in and whether the app needs one super-admin role or additional operator roles.
- Define which users can access which stores and which actions they can perform.
- Derive the minimum Shopify API scopes needed by the current inventory workflows.
- Decide file retention, log retention, backup retention, and audit history requirements.
- Confirm production hosting, database, and persistent file-storage choices.

### Phase 3 — Create the Shopify app and implement backend authentication

**Estimate: 3–4.5 days (24–36 hours)**

- Create and configure the app in the Shopify Dev Dashboard.
- Configure the required API access scopes and store installations.
- Store the client secret securely on the server.
- Implement server-side token acquisition, expiry handling, renewal, and error handling.
- Add a store installation/connection record for each authorized store.
- Ensure all Shopify API calls resolve credentials from the authenticated store context.

### Phase 4 — Add super-admin login and authorization

**Estimate: 2.5–4 days (20–32 hours)**

- Add a secure login for the central portal.
- Add user and role records, plus the stores each user may access.
- Enforce authentication and store authorization on every page and API endpoint.
- Stop relying on browser-controlled headers or local storage as an access-control mechanism.
- Add audit records for sensitive actions such as inventory changes and backup restores.

### Phase 5 — Adapt the existing inventory workflow

**Estimate: 3.5–5 days (28–40 hours)**

- Keep and connect the existing upload, preview, validation, SKU/barcode matching, quantity update, logs, and backup workflows.
- Associate every uploaded file, sync run, log, and backup with the correct store.
- Review filesystem paths and storage so data cannot cross store boundaries.
- Update the UI to make the selected store and the consequences of inventory changes clear.

### Phase 6 — Production data and deployment

**Estimate: 2–3.5 days (16–28 hours)**

- Choose and configure production database and persistent file storage.
- Migrate existing store and sync-history records where required.
- Configure HTTPS, secrets, backups, monitoring, and error reporting.
- Add app lifecycle handling, including uninstall/disconnection behavior and appropriate data cleanup.
- Prepare a rollback plan before switching production users to the new app.

### Phase 7 — Test, review, and cut over

**Estimate: 3–5 days (24–40 hours)**

- Test against development stores before production.
- Test authorized and unauthorized users, wrong-store requests, expired tokens, Shopify API errors, and store disconnection.
- Test file upload, preview, dry-run/check flows, inventory writes, backups, and restores.
- Verify that logs and files cannot be accessed across stores.
- Perform a controlled production rollout and monitor the first syncs closely.

## Key risks and estimate changes

- **Stores are not in the same Shopify organization:** the proposed internal client-credentials setup will not work for those stores; reassess distribution/authentication and increase the estimate.
- **New login/SSO requirements:** adding Google/Microsoft or company identity-provider login can add setup and testing time.
- **Large or sensitive history migration:** moving existing files, logs, backups, and SQLite data into production storage may add work.
- **UI redesign:** this estimate focuses on functionality and safe Shopify integration, not a full visual redesign.
- **Public distribution or unrelated merchants:** not included. That changes onboarding, distribution, review, privacy/compliance, support, and potentially billing requirements.
- **Billing/subscriptions:** not included.

## Existing project observations

The current repository is a Python FastAPI app with Jinja templates and JavaScript. It already contains inventory-update logic, file handling, logs, and backups, which should help reduce implementation time.

The current app also:

- Uses manually configured per-store credentials.
- Selects stores through browser-controlled state.
- Has no apparent user login or route-level authorization.
- Stores some operational data in SQLite and local directories.

Those are manageable for an internal tool, but they must be addressed before exposing the app to users as a multi-store system.

## Official references

- [Shopify: Authenticate an app for stores in your organization](https://shopify.dev/docs/apps/build/authentication-authorization/client-credentials-grant)
- [Shopify: About app authentication](https://shopify.dev/docs/apps/build/authentication-authorization)
- [Shopify: App distribution](https://shopify.dev/docs/apps/launch/distribution)
- [Shopify: App Store registration and revenue share](https://shopify.dev/docs/apps/launch/distribution/revenue-share)
- [OpenCode documentation](https://opencode.ai/docs/)
- [OpenCode Go pricing and usage](https://opencode.ai/docs/console/go/)
- [OpenCode provider setup](https://opencode.ai/docs/providers/)
