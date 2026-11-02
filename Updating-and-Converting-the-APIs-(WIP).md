## 1. Project API Development
The API's language had to be changed from PostgreSQL to MSSQL. This is still an ongoing change, with the only API route that has changedinplemented is projects.js.
### Work completed
- Created the initial `GET /api/projects` endpoint.
- Implemented retrieval of projects from `dbo.projects`.
- Joined the projects table with users and project categories.
- Returned project information as JSON.
- Used SQL Server's `recordset` response format.
- Implemented an initial `POST /api/projects` endpoint for project creation.

### Expanded project API functionality

The project route has since been rewritten to support additional operations.

The updated implementation includes:

**GET /api/projects**
- Retrieve projects.
- Search project names and descriptions.
- Filter by status.
- Filter by category.
- Sort by newest, oldest, project name, or goal hours.
- Paginate results.

**GET /api/projects/:id**
- Retrieve a specific project.
- Return project information, owner information, and category information.
- Return a not-found response if the project does not exist.

**POST /api/projects**
- Create a new project.
- Validate the project name.
- Validate the description.
- Validate positive goal hours.
- Validate the owner ID.
- Accept an optional category ID.
- Insert the project into Azure SQL.

**PUT /api/projects/:id**
- Edit an existing project.
- Update the project name.
- Update the description.
- Update goal hours.
- Update the category.
- Update the `updated_at` timestamp.
- Check the supplied owner ID against the project's owner ID.

**PATCH /api/projects/:id/cancel**
- Cancel a project.
- Update its status to `'cancelled'`.
- Preserve the project record rather than permanently deleting it.
- Update the `updated_at` timestamp.

### API implementation improvements
- Added input validation.
- Used parameterized SQL queries.
- Added error handling.
- Added JSON responses for successful and unsuccessful requests.
- Restricted sorting to predefined SQL expressions.
- Added pagination limits.

### Current implementation status
The expanded project route code has been rewritten to match the database schema. It still needs to be deployed and
tested against the actual database.

