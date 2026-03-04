# xsGrant

xsGrant is a lightweight, trust-first privilege escalation system. It provides time-bound access to protected environments by managing group membership in your identity provider, with approval flows, auditability, and automatic expiry.

Learn more at [xsgrant.com](https://xsgrant.com).

## Quick start DEMO with Docker Compose

Use the included `docker-compose.yml` to start a local evaluation environment.

### Start the stack

```bash
docker compose -p xsgrant-demo -f docker-compose.yml up -d
```

### Stop the stack

```bash
docker compose -p xsgrant-demo -f docker-compose.yml down
```

The Compose setup uses prebuilt images by default: `ghcr.io/xsgrant/releases:*`.

## Local access

After the stack is up, the following services are available locally:

- xsGrant application: http://localhost:8000
- Keycloak admin console: http://localhost:8080/admin
- Mailpit: http://localhost:8025

## Demo accounts

Use the following credentials for local evaluation:

| Purpose | Username | Password |
| --- | --- | --- |
| xsGrant application | `admin` | `admin` |
| xsGrant application | `alice` | `alice` |
| xsGrant application | `bob` | `bob` |
| Keycloak bootstrap admin | `admin` | `admin` |

## Install in your own environment

xsGrant is currently distributed as a container image.

### What you need

To run xsGrant outside the local evaluation setup, provide:

- xsGrant application image: `ghcr.io/xsgrant/releases:<tag>`
- PostgreSQL database
- one supported identity provider:
  - Keycloak (OIDC)
  - LDAP-compatible directory, including AD/LDAP environments
- SMTP server for notification emails
- xsGrant license

### Pull the image

```bash
docker pull ghcr.io/xsgrant/releases:<tag>
```

Replace `<tag>` with the release you want to run, for example `latest` or `0.9.0`.

### Run the container

```bash
docker run --name xsgrant \
  -p 8000:8000 \
  --read-only \
  --tmpfs /tmp:size=64m,noexec,nosuid \
  --cap-drop ALL \
  --security-opt no-new-privileges:true \
  --env-file .env.xsgrant \
  ghcr.io/xsgrant/releases:<tag>
```

The application listens on port `8000` in the container.

## Minimal deployment model

A minimal xsGrant deployment consists of:

- the xsGrant application container
- a PostgreSQL database
- a connection to Keycloak or LDAP/AD
- SMTP configuration for outbound notifications
- a valid xsGrant license provided at runtime

Database migrations run automatically when the application starts.

## Configuration

### Core environment variables

The following variables are required for all deployments:

```bash
IDM_PROVIDER=keycloak        # or ldap

# PostgreSQL (required)
# Option A: individual DB_* values
DB_HOST=<postgres-host>
DB_PORT=5432
DB_USER=<postgres-user>
DB_PASSWORD=<postgres-password>
DB_NAME=<postgres-db>

# Option B: full URL (overrides DB_* when set)
# DATABASE_URL=postgresql://<user>:<password>@<host>:5432/<db>

# Frontend runtime configuration
FRONTEND_API_BASE_URL=<public-xsgrant-url>
FRONTEND_AUTH_PROVIDER=oidc  # use ldap when IDM_PROVIDER=ldap

# License
XSGRANT_LICENSE_JSON=<license-string>

# SMTP
NOTIFICATION_SMTP_HOST=<smtp-host>
NOTIFICATION_SMTP_PORT=<smtp-port>
NOTIFICATION_SENDER_EMAIL=<from-email>
NOTIFICATION_APPROVE_BASE_URL=<public-xsgrant-url>
```

### Additional variables for Keycloak

```bash
KEYCLOAK_URL=<keycloak-base-url>
KEYCLOAK_REALM=<realm>
KEYCLOAK_CLIENT_ID=<service-account-client-id>
KEYCLOAK_CLIENT_SECRET=<service-account-client-secret>

# OIDC token validation
OIDC_ISSUER_URL=<issuer-url>
JWT_AUD_CLAIM=<audience-claim>

# Frontend OIDC configuration
FRONTEND_OIDC_AUTHORITY=<keycloak-realm-url>
FRONTEND_OIDC_CLIENT_ID=<frontend-client-id>
FRONTEND_OIDC_REDIRECT_URI=<public-xsgrant-url>
FRONTEND_OIDC_POST_LOGOUT_REDIRECT_URI=<public-xsgrant-url>
```

### Additional variables for LDAP / AD

```bash
LDAP_URL=<ldap://host:389 or ldaps://host:636>
LDAP_BIND_DN=<bind-dn>
LDAP_BIND_PASSWORD=<bind-password>
LDAP_USER_BASE_DN=<users-base-dn>
LDAP_GROUP_BASE_DN=<groups-base-dn>

# Schema mapping
LDAP_USER_OBJECTCLASS=<e.g. inetOrgPerson>
LDAP_USER_ID_ATTR=<e.g. uid or sAMAccountName>
LDAP_GROUP_OBJECTCLASS=<e.g. groupOfNames or group>
LDAP_GROUP_MEMBER_ATTR=<e.g. member>
LDAP_GROUP_NAME_ATTR=<e.g. cn>

# Required for LDAP token issuance/validation mode
JWT_SECRET_KEY=<long-random-secret>
JWT_AUD_CLAIM=xsgrant
```

## Required identity provider permissions

### Keycloak service account permissions

Grant the xsGrant service account client these `realm-management` client roles:

- `query-groups` to list and read groups and memberships
- `manage-users` to add and remove users from groups during JIT access changes

xsGrant does not require user creation or deletion permissions.

### LDAP / AD service account permissions

Grant the bind account permissions for the configured scopes (`LDAP_USER_BASE_DN` and `LDAP_GROUP_BASE_DN`):

- read users, including identifiers and common profile attributes
- read groups and group membership attributes
- modify membership on managed groups

xsGrant does not require password reset or user object create/delete permissions.

## Operational notes

- PostgreSQL is required.
- Use either `DB_*` variables or `DATABASE_URL`.
- If `DATABASE_URL` is set, it must start with `postgresql://`.
- `IDM_PROVIDER` must match the configured provider: `keycloak` or `ldap`.
- In hardened read-only runtime, the public key comes from the bundled file and the license must be supplied with `XSGRANT_LICENSE_JSON`.
