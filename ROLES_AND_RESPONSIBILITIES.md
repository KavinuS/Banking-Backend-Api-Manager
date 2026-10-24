# Roles and Responsibilities

Who does what in the Lanka Horizon Bank WSO2 API Manager POC. All names, partners and data are fictional.

| Role | Login | Console |
|---|---|---|
| Platform administrator | `admin` | Admin Portal: https://localhost:9443/admin |
| API publisher | `lhb_publisher` | Publisher: https://localhost:9443/publisher |
| Partner developer | `paylanka_dev`, `quickbudget_dev` | Developer Portal: https://localhost:9443/devportal |
| Unapproved developer (attacker) | `rogue_dev` | Developer Portal: https://localhost:9443/devportal |

## Login credentials

> 🔒 Passwords are **never** stored in this repository. They live only in `~/.lhb-poc.env` (chmod 600, outside git).
> Look one up with e.g. `grep LHB_ADMIN_PASS ~/.lhb-poc.env`. Rotate them with `scripts/rotate-credentials.sh`.
> Before committing, run `scripts/check-secrets.sh`.

| Username | Password variable in `~/.lhb-poc.env` | WSO2 roles |
|---|---|---|
| `admin` | `LHB_ADMIN_PASS` | admin (Platform administrator) |
| `lhb_publisher` | `LHB_PUBLISHER_PASS` | Internal/creator, Internal/publisher (API publisher) |
| `paylanka_dev` | `LHB_PAYLANKA_DEV_PASS` | Internal/subscriber, Internal/lhb_txn_partner (Partner developer, PayLanka) |
| `quickbudget_dev` | `LHB_QUICKBUDGET_DEV_PASS` | Internal/subscriber (Partner developer, QuickBudget) |
| `rogue_dev` | `LHB_ROGUE_DEV_PASS` | Internal/subscriber (Unapproved developer) |

The consoles share one sign-in session, so to switch user, log out first or use a private window. Opening the Admin Portal while signed in as `lhb_publisher` gives **403 Forbidden** by design.

## 1. Admin (Admin Portal)

The admin sets the platform rules before anyone else starts.

1. Change the default `admin/admin` password.
2. Create the staff and partner user accounts (`lhb_publisher`, `paylanka_dev`, `quickbudget_dev`, `rogue_dev`).
3. Assign roles: Publisher rights to `lhb_publisher`, subscriber rights to the partner developers.
4. Create the entitlement role that is allowed to receive `transactions:read`, and give it only to PayLanka's developer.
5. Create the rate-limit policy **LHB Partner Demo** (5 requests/min) under *Rate Limiting Policies*.
6. Monitor and govern the platform. The admin doesn't build APIs or apps.

Scripted by: `setup-throttling.sh`, `setup-scopes.sh`.

## 2. Publisher (Publisher)

The publisher builds and manages the API product.

1. Create the API by importing the OpenAPI definition for **LHB-Accounts**.
2. Point it at the backend and set the backend credential (endpoint security).
3. Allow HTTPS only.
4. Define the scopes: `accounts:read` for account details, `transactions:read` for transactions.
5. Add security policies: SQL-injection protection and CORS.
6. Choose the subscription plans partners can pick (Unlimited, LHB Partner Demo).
7. Deploy to the gateway and **Publish**, which puts the API in the Developer Portal.
8. Release a new version: create **v2**, publish it, and **Deprecate** v1.
9. Check the *Lifecycle history* (who changed what, and when).

Scripted by: `publish-api.sh`, `setup-scopes.sh`, `setup-threat-protection.sh`, `release-v2.sh`.

## 3. Partner developer (Developer Portal)

The developer onboards their own company's app (`paylanka_dev` for PayLanka Wallet, `quickbudget_dev` for QuickBudget).

1. Sign in and browse the API catalogue.
2. Read the API docs and use **Try Out**.
3. Create an **Application** (e.g. *PayLanka Wallet*).
4. **Subscribe** the application to LHB-Accounts v2 and choose a plan.
5. Generate **Production Keys** (client ID and secret).
6. Use the keys to get an access token.
7. Call the API from their app with that token.
8. Move to v2 when v1 is deprecated.

Scripted by: `onboard-partner.sh`, `get-token.sh`.

| | PayLanka | QuickBudget |
|---|---|---|
| Plan | Unlimited | LHB Partner Demo (5/min) |
| Scopes granted by the bank | `accounts:read`, `transactions:read` | `accounts:read` only |
| Customer accounts it may see | ACC-1001, ACC-1002 | ACC-2001 |

## 4. RogueApp developer (Developer Portal)

This role exists only to prove the security works.

1. Sign in, create the *RogueApp* application, and generate keys.
2. **Doesn't subscribe**, so every call is rejected with **403**.

## The order

**Admin** sets rules and users → **Publisher** builds and publishes the API → **Developer** subscribes, gets keys and calls it → **Gateway + backend** enforce everything.

See [docs/demo-script.md](docs/demo-script.md) for the demo flow and [docs/architecture.md](docs/architecture.md) for how a call is checked end to end.
