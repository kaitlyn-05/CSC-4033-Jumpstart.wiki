# API Reference

Base URL is `/api`. Bodies and responses are JSON.

**Auth column:** "Yes" means send the login token in the `X-Auth-Token` header (see [Auth and JWT](Auth-and-JWT.md)). "Optional" means the route is public but returns more when a token is sent.

**Responses:** every response has `success: true` or `success: false`. On failure the text is in `error` (projects and users routes) or `message` (all other routes), so check both.

## How a route is built

Each file in `server/routes/` is an Express router, mounted in `server/server.js`:

```js
loadRoute("projects", "./routes/projects", "/api/projects");
```

Routes get the shared Azure SQL connection pool with `req.app.locals.getPool()` and always pass values as parameters (`.input("name", sql.Int, value)`), never by building SQL strings from user input.

## Health

| Method | Path | Auth | Returns |
| --- | --- | --- | --- |
| GET | `/api/health` | No | `{ success, message }` |
| GET | `/api/hello` | No | `{ message }` |

## Users (`/api/users`)

| Method | Path | Auth | Body | Returns |
| --- | --- | --- | --- | --- |
| POST | `/register` | No | `username`, `email`, `password` | 201 `{ user, token }`. 409 if the username or email is taken. |
| POST | `/login` | No | `email`, `password` | `{ user, token }`. 401 on a wrong email or password. |
| GET | `/me` | Yes | | `{ user }` for the token's owner. |
| GET | `/:id` | No | | `{ user }` |
| PUT | `/:id` | Yes | `username`, `email` | `{ user }`. 403 unless `:id` is your own account. |

`user` is `{ user_id, username, email, created_at, status }`.

## Projects (`/api/projects`)

| Method | Path | Auth | Body | Returns |
| --- | --- | --- | --- | --- |
| GET | `/` | Optional | | `{ projects, count, total, page, totalPages }` |
| GET | `/:id` | Optional | | `{ project }` |
| POST | `/` | Yes | `project_name`, `description`, `goal_hours`, `category_id` (optional) | 201 `{ project }`. The owner is the logged-in user. |
| PUT | `/:id` | Yes | Same as POST | `{ project }`. Owner only. |
| PATCH | `/:id/cancel` | Yes | | `{ project }` with status `cancelled`. Owner only. |
| DELETE | `/:id` | Yes | | `{ project_id }`. Owner only; 403 for anyone else. |

Query options for `GET /`:

| Option | Meaning |
| --- | --- |
| `search` | Text to find in the name or description |
| `status` | `open`, `in_progress`, `completed`, or `cancelled` |
| `category_id` | Only this category |
| `owner_id` | Only this user's projects (used by My Projects) |
| `sort` | `newest` (default), `oldest`, `name`, `goal` |
| `page`, `limit` | Paging. `limit` is 1 to 100, default 10 |

A `project` from either GET has:

| Field | Meaning |
| --- | --- |
| `project_id`, `project_name`, `description`, `goal_hours`, `status` | The project itself |
| `owner_id`, `username` | Who created it |
| `category_id`, `category_name` | Category, or `null` |
| `total_hours_committed` | Hours pledged by everyone. The progress bar uses this. |
| `total_hours_completed` | Hours marked as done |
| `contributor_count` | How many people have pledged |
| `upvote_count` | Number of likes |
| `comment_count` | Number of comments and replies |
| `user_has_upvoted` | `true` if the logged-in user liked it; always `false` without a token |

Withdrawn contributions are left out of the totals.

**DELETE is permanent.** It removes the project and its contributions, contribution history, likes, comments, and file records in one transaction. Use `PATCH /:id/cancel` to keep the record.

## Likes (`/api/upvotes`)

| Method | Path | Auth | Returns |
| --- | --- | --- | --- |
| GET | `/project/:projectId` | No | `{ project_id, upvote_count }` |
| POST | `/project/:projectId` | Yes | `{ upvote_count }`. Liking twice does nothing. |
| DELETE | `/project/:projectId` | Yes | `{ upvote_count }` |

One like per user per project, enforced by the primary key on `dbo.project_upvotes`.

## Comments (`/api/comments`)

| Method | Path | Auth | Body | Returns |
| --- | --- | --- | --- | --- |
| GET | `/` | No | | `{ comments }`, newest first |
| GET | `/project/:projectId` | No | | `{ comments }`, oldest first, replies included |
| GET | `/:id` | No | | `{ comment }` |
| POST | `/` | Yes | `project_id`, `comment_text` | 201 `{ comment }` (without `username`) |
| POST | `/:id/replies` | Yes | `comment_text` | 201 `{ reply }` |
| PUT | `/:id` | Yes | `comment_text` | `{ comment }`. Your own comments only. |
| DELETE | `/:id` | Yes | | `{ comment_id }`. 403 if not yours, 409 if it has replies. |

A comment is `{ comment_id, project_id, commenter_id, username, parent_comment_id, comment_text, created_at, updated_at }`. `parent_comment_id` is `null` for a top-level comment. Text is 1 to 2000 characters.

## Contributions (`/api/contributions`)

A contribution is one user's pledge of hours to one project. Each user has at most one per project.

| Method | Path | Auth | Body | Returns |
| --- | --- | --- | --- | --- |
| GET | `/` | No | | `{ contributions }` |
| GET | `/project/:projectId` | No | | `{ contributions }` for one project |
| GET | `/user/:userId` | No | | `{ contributions }` for one user, with `project_name` |
| POST | `/` | Yes | `project_id`, `hours_committed` | `{ contribution }` |
| PATCH | `/:id/hours` | Yes | `hours_type` (`committed` or `completed`), `hours` | `{ contribution }`. Your own only. |
| PATCH | `/:id/withdraw` | Yes | | `{ contribution }` with status `withdrawn`. Your own only. |
| GET | `/:id/history` | No | | `{ history }`, each change to the hours |

How `POST /` behaves:

- First pledge on a project: creates the contribution and returns 201.
- Pledging again: adds the new hours to your existing contribution and returns 200. It also writes a row to `dbo.contribution_history`.
- Pledging after you withdrew: reactivates the contribution, starting from the hours you had already completed.
- The project must have status `open`, otherwise 404.
- The contributor is always the logged-in user. A `user_id` in the body is ignored.

`PATCH /:id/hours` sets the value rather than adding to it. Completed hours cannot go above committed hours. When they are equal, the contribution's status becomes `completed`.

## Contributors (`/api/contributors`)

| Method | Path | Auth | Returns |
| --- | --- | --- | --- |
| GET | `/project/:projectId` | No | `{ project_id, contributor_count, contributors }` |

Each contributor is `{ user_id, username, total_hours_committed, total_hours_completed, contribution_count }`. Withdrawn contributions are left out.

## Downvotes (`/api/downvotes`)

These routes exist but need a `dbo.project_votes` table that `database/JumpstarSQL.sql` does not create. The frontend does not use them.

## Which screen calls what

| Screen | Calls |
| --- | --- |
| Login / Create account | `POST /users/login`, `POST /users/register`, `GET /users/me` |
| Home | `GET /projects`, `POST` and `DELETE /upvotes/project/:id`, `GET /comments/project/:id`, `POST /comments` |
| Project details | `GET /projects/:id`, `GET /contributors/project/:id`, `POST /contributions`, likes and comments as on Home |
| My Projects | `GET /projects?owner_id=`, `GET /contributors/project/:id`, `DELETE /projects/:id` |
| Create / Edit | `POST /projects`, `PUT /projects/:id` |
