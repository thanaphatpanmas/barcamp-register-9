# Barcamp 9 · Registration

A web app for event registration with Google sign-in, participant status tracking, and an admin console.

> **Status** · Academic project · Discontinued

## Tech Stack

JavaScript, React, Vite, Tailwind CSS, Express, Passport, and MongoDB.

## Getting Started

Use Node.js and npm with a local MongoDB instance. Create `server-js/.env` with `DATABASE_URI`, `PORT=8080`, and `CLIENT_URL=http://localhost:3000`.

For Google sign-in, set `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, and `GOOGLE_CLIENT_REDIRECT_URI` using your own OAuth app. Register `http://localhost:8080/auth/google/callback` as a redirect URI. For admin sign-in, use the additional variables read by the [admin route](server-js/src/routes/adminRoute.js). [Server entry point](server-js/src/index.js) · [OAuth configuration](server-js/src/config.js).

Run each component in its own terminal from the repository root.

| Component | Commands | Local address |
| --- | --- | --- |
| Registration API | `cd server-js`, `npm ci`, `node src/index.js` | `http://localhost:8080` |
| Web app | `cd client-js`, `npm ci`, `npm run dev` | `http://localhost:3000` |

The client uses `http://localhost:8080/api` and `http://localhost:8080/auth` in local mode. Production URL overrides are defined in the [client configuration](client-js/src/services/config.js).

## Project Structure

- [client-js/](client-js/) — Registration form and admin interface.
- [server-js/](server-js/) — Registration API, Google OAuth, and database integration.
- [server-js/src/routes/](server-js/src/routes/) — Routes for participants, admins, voting, and settings.

## API Examples

| Method and path | Purpose |
| --- | --- |
| `GET /auth/google` | Begin Google sign-in. |
| `PUT /api/register` | Submit registration for the signed-in participant. |
| `POST /api/slip` | Upload the participant's registration slip. |
| `GET /api/topics` | List topics for voting. |

## Related Repositories

[Barcamp 9 · Admin](https://github.com/thanaphatpanmas/barcamp-admin-9) · [Barcamp 9 · Vote](https://github.com/thanaphatpanmas/barcamp-vote-9)

The original documentation referenced the [Barcamp 10 registration project](https://github.com/PacharaponK/barcamp10-register).
