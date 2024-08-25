# Obtaining Access Tokens


## 1. Authorization Code Grant Flow

1. **Redirect User to Authorization Server:** The user is redirected to the authorization server’s `/oauth/authorize` endpoint.

Example URL: 

``` GET /oauth/authorize?response_type=code&client_id=clientid&redirect_uri=http://yourapp.com/callback&scope=* ```


2. **Exchange Authorization Code for Access Token:** After the user authorizes the application, they are redirected back to your application with an authorization code. Exchange this code for an access token.

Example POST request:

```json
POST /oauth/token
Content-Type: application/json

{
    "grant_type": "authorization_code",
    "client_id": "client-id",
    "client_secret": "client-secret",
    "redirect_uri": "http://yourapp.com/callback",
    "code": "authorization-code"
}
```

Response:

```json
{
    "token_type": "Bearer",
    "expires_in": 3600,
    "access_token": "your-access-token",
    "refresh_token": "your-refresh-token"
}
```

[Next: Secured Endpoints](Secured Endpoints)
