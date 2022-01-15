## Overview
The authentication on the server is done using JWT. The token's payload is the user's email and role. The token is generated using the secret key specified in the *.env* file.

In the *authentication/token.auth.js*
```javascript
function generateToken(email, role) {
    return jwt.sign({ email: email, role:role}, process.env.SECRET_KEY);
}
```