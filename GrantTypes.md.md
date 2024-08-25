
#### **GrantTypes.md**

```markdown```
# OAuth 2.0 Grant Types

In our implementation, we focus on the following grant types:

- **Authorization Code Grant:** Used for server-side applications. The client directs the user to the authorization server, which then redirects back to the client with an authorization code. The client exchanges this code for an access token.
- **Password Grant:** Suitable for first-party clients where the client application is highly trusted. The user's credentials are exchanged directly for an access token.
- **Client Credentials Grant:** Used for machine-to-machine (M2M) applications, where there is no user involved. The client uses its own credentials to obtain an access token.

[Next: Obtaining Access Tokens](AccessTokens.md)
