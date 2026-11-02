## Database Development

### Initial database work
- Initially started database development using PostgreSQL.
- Created the `jumpstart` database in pgAdmin.
- Began designing the relational database structure.
- Identified the need for nine tables, including appropriate indexes, constraints, and relationships.
- Began developing the database schema.

### Database technology change
The database implementation was changed from PostgreSQL to Microsoft Azure SQL Database.

This required updating the backend from the PostgreSQL `pg` package to Microsoft's `mssql` package.

The SQL implementation was also updated to use SQL Server conventions, including:
- `dbo` schema references.
- SQL Server data types.
- SQL Server parameterized queries.
- SQL Server database connection pooling.

### Current database

**Database name:** `free-sql-db-3721301`

**SQL Server:** `jumpstart-database-new`

**Cloud provider:** Microsoft Azure

**Region:** Central US

### Projects table

The `dbo.projects` table currently contains the following columns:

| Column | Data type | Nullable |
|---|---|---|
| project_id | int | No |
| owner_id | int | No |
| category_id | int | Yes |
| project_name | nvarchar | No |
| description | nvarchar | No |
| goal_hours | decimal | No |
| status | nvarchar | No |
| created_at | datetime2 | No |
| updated_at | datetime2 | No |

### Database defaults
- `status` defaults to `'open'`.
- `created_at` defaults to `SYSUTCDATETIME()`.
- `updated_at` defaults to `SYSUTCDATETIME()`.

### Database relationships used by the project route
- `projects.owner_id` connects to `users.user_id`.
- `projects.category_id` connects to `project_categories.category_id`.

### Important database implementation detail
The project goal is stored as a DECIMAL rather than an INT. This allows project goals to contain fractional hours.

---

