# Spring Boot + Keycloak OIDC Login Demo

A small Spring Boot application that delegates sign-in to a locally run [Keycloak](https://www.keycloak.org/) server using OpenID Connect (OIDC), and restricts one endpoint by Keycloak realm role.

This is a learning project built to understand identity-provider integration. It is a local demo, not a production setup.

## What it demonstrates

- Authentication through an external identity provider (Keycloak) instead of app-managed passwords
- OIDC authorization code flow with a confidential client
- Reading user identity from the ID token
- Role-based authorization: Keycloak realm roles mapped to Spring Security authorities

## Endpoints

| Path | Access | Behavior |
|---|---|---|
| `/` | Public | Returns a plain text page |
| `/profile` | Any signed-in user | Returns the ID token claims as JSON |
| `/admin` | Users with the `admin` realm role | Returns "Admin only"; 403 without the role |

## Tech stack

- Java 21, Spring Boot 4.1.1, Maven
- Spring Security OAuth2 Client
- Keycloak 26.8.1 (Docker)

## Prerequisites

- JDK 21
- Docker Desktop (Linux containers)

## Setup

### 1. Start Keycloak

```powershell
docker run -p 127.0.0.1:8080:8080 -e KC_BOOTSTRAP_ADMIN_USERNAME=admin -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin quay.io/keycloak/keycloak:26.8.1 start-dev
```

Open http://localhost:8080/admin and sign in as `admin` / `admin` (dev only).

### 2. Configure Keycloak

1. Create a realm named `demo`.
2. Create a user (for example `myuser`) and set a non-temporary password. Fill in email, first name, and last name, otherwise Keycloak shows an "Update Account Information" screen on first login.
3. Create a realm role named `admin` and assign it to the user.
4. Create an OpenID Connect client with client ID `spring-app`:
   - Client authentication: **On** (confidential client)
   - Standard flow: enabled
   - Valid redirect URIs: `http://localhost:8081/login/oauth2/code/keycloak`
   - Web origins: `http://localhost:8081`
5. Copy the client secret from the client's **Credentials** tab.
6. Go to Client scopes > `roles` > Mappers > `realm roles` and turn on **Add to ID token**. Without this, the roles claim is missing from the ID token and `/admin` returns 403 even for users who have the role.

### 3. Run the app

The client secret is read from an environment variable and is not stored in the repository.

```powershell
$env:KEYCLOAK_CLIENT_SECRET="<your client secret>"
.\mvnw.cmd "spring-boot:run"
```

The app runs on http://localhost:8081.

## Try it

1. Open http://localhost:8081/profile and sign in as your user. You are redirected to Keycloak, then back to your claims as JSON.
2. Open http://localhost:8081/admin. Without the `admin` role you get a 403. With it, you see "Admin only".
3. To test a role change, sign out first. Roles are read from the token issued at login, so close all private windows (this clears both the app session and the Keycloak session) and sign in again.

## Design decisions

- **Confidential client with authorization code flow.** The app is a server-side web app that can keep a secret, so a confidential client is appropriate. The browser never sees the client secret.
- **Spring Security's built-in OAuth2 login** with `issuer-uri`, so provider endpoints are discovered from Keycloak's `.well-known/openid-configuration` instead of being hardcoded.
- **Custom `GrantedAuthoritiesMapper`.** Spring does not read Keycloak's `realm_access.roles` claim by default, so a mapper converts it to `ROLE_*` authorities that `hasRole("admin")` can check.
- **Secret from an environment variable**, so credentials are not committed.
- **Realm roles in the ID token.** The default Keycloak mapper puts them only in the access token. Enabling the ID token option is a deliberate demo shortcut; a production design would more likely validate roles from the access token.

## Limitations

- Local development only: Keycloak runs in `start-dev` mode over HTTP with a default admin account.
- OIDC only. No SAML.
- No logout endpoint, token refresh handling, or API (resource server) token validation.
- No automated tests.

## Possible next steps

- Add a logout flow with Keycloak's end-session endpoint
- Add a second app to demonstrate single sign-on across applications
- Add a resource server that validates JWT access tokens
- Try a SAML client in Keycloak
- Add tests with Spring Security's test support
