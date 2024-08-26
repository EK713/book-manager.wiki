## 5. Refreshing Access Tokens
Access tokens have a limited lifespan, after which they expire. You can obtain a new access token by using the refresh token.

Example POST Request:

```json
POST /oauth/token
Content-Type: application/json

{
"grant-type":"refresh_token",
"refresh_token":"your-refresh-token",
"client_id":"client-id",
"client_secret":"client-secret",
"scope":"*"
}
```

Response:

```json
{
"token_type":"Bearer",
"expires_in":3600,
"access_token":"new-access-token",
"refresh_token":"new-refresh-token"
}
```

[Next: Testing with Postman](PostmanTest)
