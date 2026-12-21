Celmis is a self-hosted AI code review and code intelligence product with single sign-on over OpenID Connect. It works with Keycloak or any OIDC provider, is configured with a handful of environment variables, and is free for up to five people signing in through it. Above five, it needs a licence that grants SSO, which on the published price list is the Business plan.

## What the SSO is, exactly

The protocol is OIDC. The web app runs the login and hands the `id_token` to the API, which verifies it against the issuer's own JWKS: signature, issuer, audience and expiry. Only RSA, PSS and EC algorithms are accepted.

People are found by issuer and subject after the first sign-in, not by e-mail.

Google sign-in is a separate, optional setting with its own variables. Password sign-in exists beside both and can be switched off.

## Configure it

SSO is off unless the issuer, the client id and the secret are all set. The `web` container reads all four names. The `api` container reads the issuer and the client id, and the bundled compose file passes each one where it is needed.

```dotenv
AUTH_OIDC_ISSUER=https://sso.example.com/realms/celmis
AUTH_OIDC_CLIENT_ID=
AUTH_OIDC_CLIENT_SECRET=
AUTH_OIDC_NAME=
```

`AUTH_OIDC_NAME` is the button label, "Sign in with <name>", and defaults to SSO.

Register this redirect URI with your identity provider:

```text
<your address>/api/auth/callback/oidc
```

`NEXTAUTH_URL` must be fixed in `.env` for that to work. To try the whole flow before touching your real directory, the product repository carries a local Keycloak with a ready realm in `deploy/keycloak/docker-compose.yml`.

## Which addresses are trusted

A new SSO identity is accepted only when its e-mail is trusted, whether it links an existing account or creates one. An address is trusted when the identity provider marks it verified.

Company directories often never set `email_verified`. There are three settings for that, in rising order of risk:

| Variable | Effect |
|---|---|
| `OIDC_TRUSTED_EMAIL_DOMAINS` | Addresses on these domains may create an account without `email_verified`. They do not link an existing account or redeem its invites unless the next setting is on |
| `OIDC_LINK_TRUSTED_DOMAINS=true` | Opt-in. An address on the list may also link an account that has never signed in, and redeem invites at that first sign-in |
| `OIDC_REQUIRE_VERIFIED_EMAIL=false` | An account may be created for every address the provider sends |

The second one comes with a stated risk: whoever gets the provider to issue such an address takes over that unused account or invite. It is off by default, and each use is audited as `sso.linked_by_trusted_domain`.

## Admin role from the identity provider

`OIDC_ADMIN_ROLE` names a realm role or group that makes a user a Celmis global admin. It is granted at every sign-in. Celmis reads it from `realm_access.roles`, from `resource_access.<AUTH_OIDC_CLIENT_ID>.roles`, or from a roles or groups claim. It does not read other clients' roles.

`OIDC_ADMIN_ROLE_SYNC=true` also revokes admin from users without the role at their next SSO sign-in. It never touches the master account.

A global admin made this way is not the superadmin. The superadmin is the master account alone, from `CELMIS_MASTER_EMAIL` and `CELMIS_MASTER_KEY` in `.env`.

## SSO only, with a way back in

To remove passwords altogether:

```dotenv
AUTH_PASSWORD_LOGIN=false
```

That turns off e-mail and password sign-in and sign-up, on the web and in the API. The recovery account keeps working. It is the way back in when the identity provider is down, and on the login page it sits behind "Administrator sign-in". Every use of it is written to the audit log.

Sign-out also ends the identity provider's session, through OpenID Connect RP-Initiated Logout. Register `<NEXTAUTH_URL>/login` as a valid post-logout redirect URI at the provider. A different address can be set with `AUTH_OIDC_POST_LOGOUT_REDIRECT_URI` on the `web` container, but the bundled compose file does not pass it from `.env`. Without it some providers show an error page after sign-out.

## What deprovisioning really does

This is the part to read before you tell a security reviewer that disabling a user in the directory locks them out.

A user disabled in the identity provider keeps the Celmis session they already hold until it expires. An SSO-only session is not renewed, so the next sign-in asks the provider again, and that is when the lock-out takes effect. How long that takes depends on the session settings of your install, so do not promise an instant lock-out from the directory alone.

For an immediate cut-off, also disable the user in Celmis, on the admin page or with the CLI. Removing a person from a workspace revokes every MCP token and connected app they hold for that workspace in the same transaction.

One more operational note. SSO-only users are stored with the auth method `oidc`, which a build without SSO cannot read.

## Seats and plans

The official build serves SSO to at most five people without a licence. A sixth is refused with `sso_seat_limit_reached`, and the five already signed in keep working. Binding an existing local account to SSO takes one of the five, not a new seat.

A licence that grants `sso` lifts the limit. It can carry an `sso_seats` number, and without one SSO is unlimited. On the [pricing page](/pricing/):

| Plan | People | Single sign-on |
|---|---|---|
| Community, free | up to 5 | 5 people |
| Team, $15 per seat a month | 6 to 50 | 5 people |
| Business, $29 per seat a month | 6 to 200 | everyone |

Both paid plans are billed yearly. The licence is a signed token checked offline at start-up, so it works in a closed network. A global admin pastes it under Admin, Health, in the Edition card, and presses Activate. The same page shows seats used and the limit.

A lapsed licence changes the limit, never who is signed in. People who have accounts keep working.

## What it does not do

- It does not document SAML or SCIM. The protocol described is OIDC, and accounts are created at first sign-in.
- It does not map directory groups to workspaces, teams or workspace roles. The one role it reads from the provider is the global admin role. Workspace membership comes from invites, access requests and the Users page.
- It does not make SSO a condition of security controls. The audit log, access rules and secret redaction are in the AGPL-3.0 core. SSO, review analytics and making a repository share are the separately licensed features.
- It does not run as a hosted service. There is no cloud edition. Celmis runs under `docker compose` on one machine, next to your identity provider.

## FAQ

### Is SSO free?

For up to five people signing in through it, yes, in every edition. For everyone, it needs a licence that grants SSO, which is the Business plan at $29 per seat a month, billed yearly.

### Can we disable passwords completely?

Yes, with `AUTH_PASSWORD_LOGIN=false`. The master account stays as a recovery path behind "Administrator sign-in".

### Does SSO also cover coding agents?

Yes. An MCP client's browser sign-in sends the person to the same login, SSO or password, before the consent page. See [an MCP server for your codebase](/mcp-server-for-codebase/).

The base install is in the [guide](/docs/guide/#quick-start), the review setup in [self-hosted AI code review](/self-hosted-ai-code-review/), and the cost against other tools on the [comparison page](/compare/). More pages like this are under [guides](/guides/).
