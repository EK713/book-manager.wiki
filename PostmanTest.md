## 6. Testing with Postman

### Step 1: Obtain Access Token
* Create a new POST Request in Postman.
* Set the URL to ```http://yourapp.com/oauth/token```.
* Set the Body to **raw** and select **JSON**.
* Paste the appropriate JSON payload for either the Authorization Code Grant, Password Grant, or Client Credentials Grant Flow.

### Step 2: Access a Secured Endpoint
* Create a new GET request.
* Set the URL to the secured endpoint (e.g., ```http://yourapp.com/api/books```).
* In the Headers tab, add an Authorization header with the value Bearer your-access-token.

### Step 3: Refresh Access Token
* Repeat the process to obtain a new access token using the refresh token.

Example of a Successful Postman Test:

<img width="559" alt="image" src="https://github.com/user-attachments/assets/937a0dc3-55b0-4616-9150-d8739cb2e670">

