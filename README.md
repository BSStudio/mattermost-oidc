<p align="center">
  <img src="https://raw.githubusercontent.com/BSStudio/.github/main/assets/bss-logo.png" width="40%" alt="Budavári Schönherz Stúdió logo">
</p>

---

# OIDC SSO Provider for Mattermost

A generic OpenID Connect (OIDC) SSO provider for Mattermost, maintained by Budavári Schönherz Stúdió. It started as a fork of [toowoxx/mattermost-oidc](https://github.com/toowoxx/mattermost-oidc) by Toowoxx IT GmbH, who wrote the provider and the original patch. Any OIDC-compliant IdP should work; we run it against authentik, and the original project verified it against Entra ID.

## Features

- OIDC Discovery: authorization, token, and UserInfo endpoints resolved from `.well-known/openid-configuration`
- Account linking: existing accounts migrate to OIDC on first login — automatic for ordinary accounts, gated for privileged ones
- Username, name and email refreshed from UserInfo on each login (via Mattermost's OAuth flow); claims-based custom attribute sync, added in Mattermost v12.1, is not supported
- Delivered as a Go module plus a small patch against upstream Mattermost — no fork

## Compatibility

| Mattermost | Patch                                                              | Go      |
| ---------- | ------------------------------------------------------------------ | ------- |
| v12.1.1    | [`mattermost-v12.1.1.patch`](patches/mattermost-v12.1.1.patch)     | 1.26.10 |
| v12.0.1    | [`mattermost-v12.0.1.patch`](patches/mattermost-v12.0.1.patch)     | 1.26.10 |
| v11.11.1   | [`mattermost-v11.11.1.patch`](patches/mattermost-v11.11.1.patch)   | 1.26.7  |
| v11.10.1   | [`mattermost-v11.10.1.patch`](patches/mattermost-v11.10.1.patch)   | 1.26.7  |
| v11.9.0    | [`mattermost-v11.9.0.patch`](patches/mattermost-v11.9.0.patch)     | 1.26.4  |
| v11.8.1    | [`mattermost-v11.8.1.patch`](patches/mattermost-v11.8.1.patch)     | 1.26.3  |
| v11.7.17   | [`mattermost-v11.7.17.patch`](patches/mattermost-v11.7.17.patch)   | 1.26.10 |
| v11.2.4    | [`mattermost-v11.2.4.patch`](patches/mattermost-v11.2.4.patch)     | 1.24.6  |
| v11.1.3    | [`mattermost-v11.1.3.patch`](patches/mattermost-v11.1.3.patch)     | 1.24.6  |
| v11.0.7    | [`mattermost-v11.0.7.patch`](patches/mattermost-v11.0.7.patch)     | 1.24.6  |
| v10.11.10  | [`mattermost-v10.11.10.patch`](patches/mattermost-v10.11.10.patch) | 1.24.6  |

The v11.2.4 and older patches predate Mattermost's v11.6 `OAuthProvider` change, which the current module follows: build those versions from this repository at [`5fed1ce`](https://github.com/BSStudio/mattermost-oidc/tree/5fed1ce9d7fe0bf296b07c54ab6bf2b5c888c449), patch and module together.

> **Why this exists**: Mattermost Team Edition (the libre/AGPL build) ships SAML, Google, and Microsoft 365 SSO behind an enterprise license — only GitLab SSO is enabled there. Many self-hosted deployments worked around this by pointing Mattermost's GitLab SSO at a GitLab instance that itself federated to the real IdP. In v11.0, GitLab SSO has also been moved out of Team Edition, so even that workaround is gone. This module restores OIDC directly in Team Edition, letting Mattermost talk to any OIDC IdP without a license or a GitLab intermediary.

## Quick Start

### 1. Clone this repository

```bash
git clone https://github.com/BSStudio/mattermost-oidc.git
```

### 2. Development with Nix (recommended)

```bash
cd mattermost-oidc
nix develop  # Sets up Go 1.26 and GOPRIVATE automatically
go test ./...
go build ./...
```

### 3. Apply the patch to upstream Mattermost

There is no Mattermost fork — the integration is a `git apply` against an upstream checkout. Clone it as a sibling of this repository:

```bash
git clone --depth 1 --branch v12.1.1 https://github.com/mattermost/mattermost.git ../mattermost
```

Apply the OIDC patch. It adds the `go.mod` `require`/`replace`, the `main.go` blank import, removes the email-user guard in `user.go`, and opens the OpenID frontend props without a license check:

```bash
cd ../mattermost && git apply ../mattermost-oidc/patches/mattermost-v12.1.1.patch
```

(Optional) For an AGPL-only build, remove the enterprise directory and strip its import:

```bash
rm -rf server/enterprise
sed -i '/Enterprise Imports/d; /github.com\/mattermost\/mattermost\/server\/v8\/enterprise/d' \
  server/cmd/mattermost/main.go
```

Create a `go.work` in the common parent so the server resolves `mattermost-oidc` locally:

```bash
cd ..
cat > go.work <<'EOF'
go 1.26.10

use (
    ./mattermost/server
    ./mattermost/server/public
    ./mattermost-oidc
)
EOF
```

**Note:** `server/public` must be in the `use` list — the Mattermost server references in-tree `server/public` symbols that are newer than the tagged release on the module proxy, so omitting it breaks the build with errors such as `undefined: model.AccessControlPolicyVersionV0_2`, `model.SystemServerId`, `utils.Pager` or `license.Limits` — all real symbols, just not in the tag. This mirrors Mattermost's own `make setup-go-work` (`go work use ./public`).

**Note:** Mattermost doesn't publish `server/v8` to the Go module proxy. Set `GOPRIVATE=github.com/mattermost/*` when building.

### 4. Configure Mattermost

In `config.json` or via environment variables:

```json
{
  "OpenIdSettings": {
    "Enable": true,
    "Id": "your-client-id",
    "Secret": "your-client-secret",
    "DiscoveryEndpoint": "https://your-idp.com/.well-known/openid-configuration",
    "Scope": "openid email profile",
    "ButtonText": "Login with SSO",
    "ButtonColor": "#0058CC"
  }
}
```

Or using environment variables:

```bash
MM_OPENIDSETTINGS_ENABLE=true
MM_OPENIDSETTINGS_ID=your-client-id
MM_OPENIDSETTINGS_SECRET=your-client-secret
MM_OPENIDSETTINGS_DISCOVERYENDPOINT=https://your-idp.com/.well-known/openid-configuration
```

### 5. Build and run

```bash
cd mattermost/server
make build
./bin/mattermost server
```

See [docs/deployment-guide.md](docs/deployment-guide.md) for the Docker build.

## Configuration Reference

| Setting                | Type   | Default                  | Description                                                                                                                                                      |
| ---------------------- | ------ | ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Enable`               | bool   | `false`                  | Enable OIDC authentication                                                                                                                                       |
| `Id`                   | string | `""`                     | OAuth client ID                                                                                                                                                  |
| `Secret`               | string | `""`                     | OAuth client secret                                                                                                                                              |
| `DiscoveryEndpoint`    | string | `""`                     | OIDC discovery URL. When set, `AuthEndpoint`/`TokenEndpoint`/`UserAPIEndpoint` are resolved from it.                                                             |
| `AuthEndpoint`         | string | `""`                     | Authorization endpoint (ignored if `DiscoveryEndpoint` is set)                                                                                                   |
| `TokenEndpoint`        | string | `""`                     | Token endpoint (ignored if `DiscoveryEndpoint` is set)                                                                                                           |
| `UserAPIEndpoint`      | string | `""`                     | UserInfo endpoint (ignored if `DiscoveryEndpoint` is set)                                                                                                        |
| `Scope`                | string | `"openid email profile"` | OAuth scopes to request                                                                                                                                          |
| `ButtonText`           | string | `"OpenID Connect"`       | Login button text                                                                                                                                                |
| `ButtonColor`          | string | `"#145DBF"`              | Login button color                                                                                                                                               |
| `UsePreferredUsername` | bool   | `false`                  | When `true`, the username is taken from the `preferred_username` claim (local part before `@`). When `false` (default), it is derived from the email local part. |

One setting lives outside `OpenIdSettings`, in the server's process environment:

| Variable                              | Default | Description                                                                                                                                                                                                                                    |
| ------------------------------------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `MM_OIDC_LINK_PRIVILEGED_ACCOUNTS`    | unset   | Comma-separated email addresses of _privileged_ accounts (`system_admin` and friends) that may be linked to OIDC. Ordinary accounts link without being listed; privileged ones never do unless named. See [Account Linking](#account-linking). |
| `MM_OIDC_LINK_REQUIRE_VERIFIED_EMAIL` | `false` | When `true`, linking additionally requires the IdP to assert `email_verified: true`. Off by default because many IdPs emit `false` for every user. See [Account Linking](#account-linking).                                                    |

## OIDC Claims Mapping

| OIDC Claim           | Mattermost Field         | Notes                                                                                                                                                             |
| -------------------- | ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sub`                | `AuthData`               | Unique user identifier (required)                                                                                                                                 |
| `email`              | `Email`                  | Required, lowercased                                                                                                                                              |
| `email_verified`     | `EmailVerified`          | Passed through from the IdP                                                                                                                                       |
| `preferred_username` | `Username`               | Used **only** when `UsePreferredUsername` is `true` (split on the first `@`); otherwise the username is the local part of `email`. Sanitized via `CleanUsername`. |
| `given_name`         | `FirstName`              |                                                                                                                                                                   |
| `family_name`        | `LastName`               |                                                                                                                                                                   |
| `name`               | `FirstName` + `LastName` | Used when `given_name`/`family_name` are absent; split on the first space                                                                                         |

## Identity Provider Setup

We run it against authentik. The original project's setup for Entra ID:

1. Register a new application in Entra ID.
2. Set the redirect URI to `https://your-mattermost.com/signup/openid/complete`.
3. Create a client secret.
4. Discovery endpoint: `https://login.microsoftonline.com/{tenant}/v2.0/.well-known/openid-configuration`.

Other OIDC-compliant IdPs should work the same way — point at their discovery endpoint and supply client ID/secret. Neither we nor the original project have run them.

## Account Linking

When an OIDC login arrives with a `sub` this Mattermost has never seen, and the email in the token matches an existing **non-OIDC** account (`gitlab`, `google`, `saml`, `ldap`, or a plain password account), that account is moved onto the new `sub` — it keeps its ID, channels, posts and roles, and from then on signs in via OIDC. That is how an existing user base migrates to OIDC, and it happens on the user's own first login: nothing to schedule, nothing to prepare per person.

Linking trusts the IdP's `email` claim to identify the account, so it is refused where a wrong answer would cost the most:

| Existing account                                                                                                                         | Linked on first OIDC login?                            |
| ---------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| Any non-OIDC account holding only `system_user`, `system_guest`, `system_post_all`, `system_post_all_public`, `system_user_access_token` | Yes, automatically                                     |
| Holding any other system role — `system_admin`, `system_manager`, `system_user_manager`, `system_read_only_admin`, …                     | Only while named in `MM_OIDC_LINK_PRIVILEGED_ACCOUNTS` |
| Bot account                                                                                                                              | Never                                                  |
| Already on OIDC with a different `sub`                                                                                                   | Never — a different `sub` is a different person        |

Every row above additionally requires the IdP to assert `email_verified: true` when [`MM_OIDC_LINK_REQUIRE_VERIFIED_EMAIL`](#requiring-a-verified-email) is on. It is off by default.

The role check is a permit-list, not a blocklist: a system role introduced by a future Mattermost release counts as privileged until somebody decides otherwise, rather than becoming quietly linkable the day it ships.

### Migrating a privileged account

Admins have to move to OIDC too, so there is an escape hatch:

```bash
MM_OIDC_LINK_PRIVILEGED_ACCOUNTS=admin@example.com,other.admin@example.com
```

Comma-separated, matched case-insensitively, whitespace around entries ignored. Read from the process environment on each login attempt, so changing it needs a restart. Set it, deploy, have them log in, confirm the log line, empty it on the next deploy. While an address sits in that list, anyone who can set that address at the IdP can take the account over — keep the window short.

Every decision is logged with the email, previous auth service, incoming `sub`, roles and the reason: `Info` when an account is linked, `Warn` when one is refused. A refusal is what an attempted takeover looks like, so both are worth alerting on.

### Requiring a verified email

The gate above trusts the `email` claim to identify the account. Set this to make it demand that the IdP actually vouched for the address:

```bash
MM_OIDC_LINK_REQUIRE_VERIFIED_EMAIL=true
```

With it on, an OIDC login whose `email_verified` claim is not `true` links nothing — ordinary account or named admin alike. It sits above the role check on purpose: being named in `MM_OIDC_LINK_PRIVILEGED_ACCOUNTS` is not an exemption, and an unverified address is worth noticing _before_ an admin account moves. Verified email is necessary, not sufficient: privileged accounts still need naming.

**Off by default**, because it is only meaningful if the claim is. authentik emits `email_verified: false` for every user unless a property mapping says otherwise, and Entra ID's value tracks the tenant rather than the mailbox — turning this on against either as shipped refuses every migration. Turn it on once your IdP derives the claim from real mailbox confirmation. A property mapping hardcoded to `true` satisfies the check for everybody and buys nothing.

Values are parsed with Go's `strconv.ParseBool` — `true`, `1`, `false`, `0` and friends. `yes` and `on` are _not_ recognised and fall back to the default; the effective setting and the claim value both appear in every decision log line, so a typo is visible rather than silent.

### Why the gate is on roles

Mattermost stores roles on the user row and never recomputes them from claims, so a linked account keeps whatever it had. That is what separates a mis-linked ordinary member (identity theft, recoverable) from a mis-linked admin (privilege escalation). Gating on the target's roles blocks the second outcome permanently while leaving the first to the IdP, which is where email trust actually belongs.

Two things it does not cover, deliberately:

- **Team and channel administration** ride along regardless. Those live in `TeamMembers`/`ChannelMembers`, which `IsSameUser` has no store handle to read.
- **Mailbox ownership**, unless you turn on [`MM_OIDC_LINK_REQUIRE_VERIFIED_EMAIL`](#requiring-a-verified-email). Left off by default because most IdPs do not emit a meaningful `email_verified`; with it on, the ordinary-member case closes too and the role gate becomes a second line rather than the only one.

**Verified cases:** GitLab → OIDC and password/email auth → OIDC. Other source auth services (`google`, `office365`, `saml`, `ldap`) are handled symmetrically in code (`openid/openid.go`), but we have not exercised those paths in production.

To remove linking entirely, revert the `server/channels/app/user.go` hunk in the patch: upstream then refuses to link password accounts, and `IsSameUser` still gates the rest. The `main.go`, `client.go`, and `go.mod` hunks are required regardless.

## Security

- State parameter validation is handled by Mattermost's OAuth core (timestamp, nonce, signature; one-time use; 30-minute expiry).
- `sub` is used as `AuthData` — a stable identifier that does not change when the user's email or username changes.
- The `email` claim identifies existing accounts on first login, so it is trusted only where a wrong answer is recoverable: privileged accounts and bots are never linked on the strength of an email alone (see [Account Linking](#account-linking)).
- `GetUserFromIdToken` deliberately returns nothing, so core falls back to the authenticated UserInfo endpoint instead of trusting an unvalidated ID token.
- HTTPS is required for OIDC endpoints in production.

## Contributing

We follow the latest Mattermost release and accept contributed patches for ESR versions: see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

AGPL-3.0 — see [LICENSE](LICENSE).
