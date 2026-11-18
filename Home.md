# Jumpstart Wiki

Jumpstart is a crowdsourced project board: people post project ideas, and other users like them, comment on them, and pledge hours.

## Pages

- [Auth and JWT](Auth-and-JWT.md): how login works, how to set up the token secret, and how to protect a route.
- [API Reference](API-Reference.md): every endpoint, what it needs, and what it returns.

## How the pieces fit on Azure

| Piece | Folder | Azure resource | Deployed by |
| --- | --- | --- | --- |
| Frontend (React, webpack) | `FrontendAlpha/` | Static Web App `witty-island-0815ec410` | `.github/workflows/azure-static-web-apps-witty-island-0815ec410.yml` |
| Backend (Node, Express) | `server/` | App Service `Jumpstart` | `.github/workflows/main_jumpstart.yml` |
| Database | `database/JumpstarSQL.sql` | Azure SQL | Run by hand |

Both workflows run on every push to `main`, so merging to `main` is the deploy.

The browser only ever talks to the Static Web App. The frontend calls relative `/api/...` URLs and Azure passes those to the App Service. That link is configured in Azure, not in this repo.

The backend connects to Azure SQL with Entra ID (`azure-active-directory-default`), so there is no database password anywhere. In Azure it uses the App Service's identity. On your own machine it uses whoever is signed in with `az login`, and that account needs access to the database.

## Running it locally

Backend (`server/`), port 5000:

```
npm install
npm run dev
```

It needs a `server/.env` file (git-ignored, never commit it):

```
AZURE_SQL_SERVER=<server>.database.windows.net
AZURE_SQL_DATABASE=<database name>
AZURE_SQL_PORT=1433
JWT_SECRET=<long random string>
```

Frontend (`FrontendAlpha/`), port 3000:

```
npm install
npm start
```

The webpack dev server forwards `/api` to `http://localhost:5000`, so the same relative URLs work locally and in Azure.

## Things worth knowing

- The `client/` folder is a leftover Vite starter. It is not deployed.
- `database/schema.sql` is an older PostgreSQL draft. The live database is Azure SQL, built from `JumpstarSQL.sql`.
- `server/routes/downvotes.js` reads a `dbo.project_votes` table that `JumpstarSQL.sql` does not create. Likes use `dbo.project_upvotes` through `/api/upvotes`.

