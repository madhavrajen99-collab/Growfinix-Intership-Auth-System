# Secure Authentication System
React, Tailwind CSS, Node.js, Express, MongoDB, JWT.

## Run
Needs Node 20.6+ and MongoDB (local, or a free MongoDB Atlas connection string).

1. `cd server && npm install && cp .env.example .env` then edit `.env`
2. `npm run dev`
3. In a second terminal: `cd client && npm install && npm run dev`
4. Open http://localhost:5173

## API
| Method | Route | Purpose |
|---|---|---|
| POST | /api/auth/register | Create account |
| POST | /api/auth/login | Log in |
| GET | /api/auth/me | Validate token, return user |
| POST | /api/auth/logout | Clear cookie |

## How security works
- Passwords are hashed with bcrypt (cost 12); plain text is never stored.
- The JWT lives in an httpOnly cookie, so page scripts cannot read it. It expires in 1 hour.
- `secure` is on in production (HTTPS only).
- POST requests from other origins are rejected (CSRF protection).
- Login and registration are rate limited.
- Logout clears the cookie; a copied token stays valid until it expires.

## Deploying
Server: set NODE_ENV=production, CLIENT_URL (no trailing slash), MONGO_URI, JWT_SECRET.
Client: set VITE_API_URL to the server URL. Some browsers block cross-site cookies, so
it is more reliable to proxy `/api` through the frontend host and leave VITE_API_URL empty.
