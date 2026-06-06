# AGENTS.md

## Cursor Cloud specific instructions

### Product overview

This repo is the **E-Voting System API Server** — a Node.js/Express REST backend for Nigerian e-voting. There is no frontend in this repo; development and E2E testing are API-level (curl, Postman, or Swagger UI at `/api/v1/docs`).

### Services

| Service | Port | Notes |
|---------|------|-------|
| MongoDB | 27017 | Required. Must be running before starting the API. |
| E-Voting API | 8000 (default) | `node index.js` from repo root |

### Environment variables

Create a `.env` file in the repo root (gitignored). Required:

- `MONGODB_URI` — e.g. `mongodb://127.0.0.1:27017/e-voting`
- `JWT_SECRET` — any secret string for local dev

Optional: `PORT` (default 8000), `FRONTEND_URL`, `NODE_ENV`.

There is no `.env.example` in the repo; copy the values above when setting up locally.

### Starting MongoDB (no systemd in Cloud Agent VMs)

Cloud Agent VMs do not use systemd. Start MongoDB manually before the API:

```bash
sudo mkdir -p /var/lib/mongodb && sudo chown mongodb:mongodb /var/lib/mongodb
sudo -u mongodb mongod --dbpath /var/lib/mongodb --bind_ip 127.0.0.1 --port 27017 --fork --logpath /tmp/mongod.log
```

Verify with: `mongosh --eval 'db.runCommand({ ping: 1 })'`

MongoDB is installed via `mongodb-org` (apt). It is **not** started by the VM update script.

### Running the API

```bash
node index.js
```

There is no `start` script in `package.json`. Swagger UI is served at `http://127.0.0.1:8000/api/v1/docs/`.

### Seeding data

Voters and parties must exist in MongoDB before login/voting works. Sample JSON lives under `controlpanel/` (`e-voting-server.users.json`, `e-voting-server.parties.json`). The bundled `controlpanel/index.mjs` CLI is broken; seed via a one-off Node script using the Mongoose models, or insert manually with `mongosh`.

Seed data may contain `employmentStatus` values outside the schema enum (`Employed`, `Unemployed`, `Student`, `Retired`); map invalid values when importing.

Example test voter from seed data: `voterID` `34893038303`, `fullName` `John Doe`.

### Lint / test

- **Lint:** No ESLint or other linter configured.
- **Tests:** `npm test` is a placeholder and exits with code 1. No automated test suite.

### Typical E2E API flow

1. `POST /api/users/login` with `{ "voterID": 34893038303 }` → JWT
2. `GET /api/parties/parties` with `Authorization: Bearer <token>`
3. `POST /api/parties/vote` with `{ "fullName": "John Doe", "partyId": "<id>" }`
4. `GET /api/parties/voteCounts` with Bearer token
