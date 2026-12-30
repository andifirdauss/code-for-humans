# Authentication: establishing identity

Trace one request from sign-in to the protected endpoint. Identify the trusted issuer, the configured authentication scheme and what the client actually sends. These terms answer different questions:

- **OAuth 2.0** lets a client obtain an access token for a resource. It is not by itself a user sign-in protocol.
- **OpenID Connect** adds identity to OAuth. The client validates an ID token to learn who signed in. That token is not an API access token.
- **JWT** is a token format, not a login flow. An access token can instead be opaque. Decoding a JWT proves nothing about its authenticity.
- **Cookies** can maintain a browser session after sign-in. Keep a working session design; don't add bearer tokens just to return JSON. Use HTTPS, Secure and HttpOnly cookies, an appropriate SameSite policy and anti-forgery checks on state changes.

For example, user 42 signs in to a web portal. Its session cookie identifies the browser to the portal. To call a separate billing API, the portal presents an access token intended for billing. Use the project's supported authentication handler. For signed JWTs, require the trusted issuer, valid signature with approved keys and algorithms, expected audience and valid lifetime. Never log credentials or tokens.

Verify the billing API returns 401 for missing, expired or wrong-audience credentials, not a login page. A valid identity still needs authorization for invoice 1001.

[Bearer authentication](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/configure-jwt-bearer-authentication) · [Cookie authentication](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/cookie)
