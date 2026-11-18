# Auth and JWT

Jumpstart uses its own accounts (email and password) and a JSON Web Token (JWT) to remember who is logged in. There are no sessions and no cookies.

## The flow

1. The user registers (`POST /api/users/register`) or logs in (`POST /api/users/login`).
2. The server checks the password against the bcrypt hash in `dbo.users` and sends back a signed token plus the user.
3. The frontend saves the token in `localStorage` under `jumpstartToken`.
4. Every later request sends the token in the `X-Auth-Token` header.
5. The server verifies the token and puts its contents on `req.user`.
6. Logging out just deletes the token from `localStorage`.

When the page reloads, the frontend calls `GET /api/users/me` with the saved token. If that fails, the token is thrown away and the user goes back to the welcome screen.

## Why `X-Auth-Token` and not `Authorization`

Azure Static Web Apps replaces the `Authorization` header before the request reaches the App Service, so a token sent there never arrives. Sending it in our own header avoids that. Do not "fix" this back to `Authorization: Bearer`; it will work locally and break in Azure.

## What is in the token

Created in `generateToken()` in `server/routes/users.js`:

| Field | Value |
| --- | --- |
| `user_id` | The user's ID in `dbo.users` |
| `username` | The user's username |
| Expires | 1 day after login |

It is signed with `JWT_SECRET`. Anyone can read a token's contents, so never put anything private in it. Nobody can change it without the secret.

## Setting up `JWT_SECRET`

The secret is one long random string. Make one with:

```
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

**In Azure:** portal > App Service `Jumpstart` > Environment variables > App settings > add `JWT_SECRET` > Apply. The app restarts on its own.

**Locally:** add `JWT_SECRET=...` to `server/.env`.

Rules:

- Use a different secret locally than in Azure.
- Never commit it. `.env` is git-ignored; keep it that way.
- Changing the secret logs everyone out, because old tokens stop verifying.
- If it is missing, login fails with "Unable to log in." and the server log says `JWT_SECRET is not configured.`

## Passwords

- Hashed with bcrypt (cost 12) before saving. The plain password is never stored or logged.
- Must be 8 to 72 characters. Usernames are 3 to 30 characters.
- `password_hash` is never returned by the API.

## Protecting a route

`server/middleware/auth.js` exports two middlewares.

**Login required.** Sends 401 if the token is missing, invalid, or expired:

```js
const authenticateToken = require("../middleware/auth");

router.post("/", authenticateToken, async (req, res) => {
    const userId = req.user.user_id; // from the verified token
});
```

**Login optional.** For public routes that show extra details to logged-in users. `req.user` is `null` for visitors:

```js
router.get("/", authenticateToken.optional, async (req, res) => {
    const userId = req.user ? req.user.user_id : null;
});
```

The one rule that matters: **take the user ID from `req.user`, never from the request body or URL.** Anything the browser sends can be faked; the token cannot. Ownership checks follow the same idea, for example `WHERE project_id = @project_id AND owner_id = @owner_id` with `owner_id` set from `req.user.user_id`.

## Calling the API from the frontend

`FrontendAlpha/App.jsx` has one helper that adds the header and turns error responses into exceptions:

```js
const data = await callApi('/contributions', {
  method: 'POST',
  token,
  body: { project_id: 12, hours_committed: 5 },
});
```

## Status codes

| Code | Meaning |
| --- | --- |
| 401 | No token, or the token is invalid or expired. Log in again. |
| 403 | Logged in, but not allowed (not your project, comment, or account). |

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| Works locally, 401 in Azure | Token sent in `Authorization` instead of `X-Auth-Token`. |
| Everyone logged out after a deploy | `JWT_SECRET` was changed or removed in App Service settings. |
| 401 a day after logging in | Token expired. That is normal; log in again. |
| "Unable to log in." for a correct password | `JWT_SECRET` is not set on the server. |
