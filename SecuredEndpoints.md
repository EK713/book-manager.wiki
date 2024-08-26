## 4. Using Access Tokens to Access Secured Endpoints
Once an access token is obtained, it can be used to access secured endpoints by including it in the Authorization header of your HTTP requests.

Example of GET Request to a Secured Endpoint:

```json
GET /api/books
Authorization: Bearer your-access-token
```

[Next: Refreshing Access Tokens](RefreshingAccessTokens)