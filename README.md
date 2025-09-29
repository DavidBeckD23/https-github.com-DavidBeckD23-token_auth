# token_auth

Example demonstrating token-based authentication (JWT) with Express and Mongoose.

Dependencies
- express
- jsonwebtoken
- bcryptjs
- mongoose
- body-parser

Setup
1. Install dependencies: `npm install`
2. Configure your environment (JWT secret, MongoDB URI) in `app.js` or environment variables.
3. Start the app: `node app.js`
4. Use the auth routes in `routes/auth.js` to register/login and receive a JWT.

Notes
- Tokens are signed with `jsonwebtoken`. Keep your secret safe.
- For protected routes, verify the JWT on incoming requests.
