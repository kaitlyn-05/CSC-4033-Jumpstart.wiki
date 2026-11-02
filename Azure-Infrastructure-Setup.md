## 1 - Work Completed and Current Azure Resources
### Work completed
- Created an Azure resource group named `jumpstart`.
- Created an Azure SQL Server.
- Created an Azure SQL Database.
- Created an Azure App Service plan.
- Created an Azure App Service named `Jumpstart`.
- Configured the backend to use Azure SQL.
- Configured the backend to use Microsoft Entra authentication.
- Granted the App Service identity database permissions.
- Configured database access for the application.

### Current Azure resources

| Resource | Name |
|---|---|
| Resource group | jumpstart |
| App Service | Jumpstart |
| App Service plan | ASP-jumpstart-a562 |
| SQL Server | jumpstart-database-new |
| SQL Database | free-sql-db-3721301 |
| Region | Central US |

### Database permissions
- Configured the App Service identity to access Azure SQL.
- Granted database reader and writer permissions (`db_datareader` and `db_datawriter`).
- Confirmed that the application could execute database queries.

### Backend authentication configuration
The backend uses Microsoft Entra default authentication through the `mssql` package.

The connection uses encrypted communication and does not trust an unverified server certificate.

---

## 2 – Backend and Azure SQL Integration

### Work completed
- Replaced the original PostgreSQL database connection with Azure SQL.
- Installed and configured the `mssql` package.
- Updated the backend database connection logic.
- Implemented database connection pooling.
- Configured environment variables for the SQL Server connection.
- Exposed the database connection function through `app.locals.getPool`.
- Updated backend routes to retrieve the shared connection pool.
- Tested database queries through the deployed backend.

### Backend database configuration
The backend uses:
- `mssql` for database communication.
- Microsoft Entra default authentication.
- Environment variables for server, port, and database configuration.
- Connection encryption.
- A reusable database connection pool.

### Important implementation correction
The database connection function must be called when retrieving the pool:

```javascript
const pool = await req.app.locals.getPool();
```

It should not simply reference the function without invoking it.

### Integration testing
The `/api/projects-test` endpoint successfully returned a project count of zero.

This established that:
1. The backend was deployed.
2. The backend could authenticate with Azure SQL.
3. The backend could execute SQL queries.
4. The database connection was functioning.

---

