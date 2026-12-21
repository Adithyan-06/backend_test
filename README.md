# Authentication and Task Management API

A REST API built with **Node.js**, **Express**, **PostgreSQL**, and **Supabase Auth**. It supports user registration, login, logout, JWT-based authentication for protected routes, and task CRUD operations. Docker Compose runs the API and database together.

## Features

- Register and log in users with Supabase Auth.
- Verify JWT access tokens for protected routes.
- Log out authenticated users.
- Protect profile and dashboard routes with authentication middleware.
- Create, list, retrieve, update, and delete tasks.
- Store task data in PostgreSQL.
- Initialize the `tasks` table automatically and add sample tasks when it is empty.
- Use parameterized SQL queries.
- Persist database data in a Docker named volume.
- Explore the API with Swagger UI.

## Requirements

- Docker with the Compose plugin
- A Supabase project

## Run with Docker Compose

Copy the environment example and add your Supabase project values:

```bash
cp .env.example .env
```

Set `SUPABASE_URL` to the project URL and `SUPABASE_KEY` to the Supabase anon/publishable key in `.env`. Never commit your real `.env` file or expose secret credentials.

Start the API and database from the project directory:

```bash
docker compose up --build
```

The API is available at `http://localhost:3000`. Swagger UI is at `http://localhost:3000/docs`.

Compose starts PostgreSQL 16 and waits for its health check before starting the API. The database is configured with the `tasks` database and a `taskdata` named volume. Compose sets `DATABASE_URL` for the API and loads the Supabase variables from `.env`.

Stop the containers:

```bash
docker compose down
```

The `taskdata` volume keeps the database contents when containers are stopped or recreated. To delete the database data as well, run:

```bash
docker compose down --volumes
```

## Run locally

For running the API with Node.js instead of Docker, install dependencies and configure PostgreSQL and Supabase in `.env`:

```bash
npm install
npm start
```

Alternatively, export the variables directly:

```bash
DATABASE_URL=postgres://postgres:dev@localhost:5432/tasks \
SUPABASE_URL=https://your-project.supabase.co \
SUPABASE_KEY=your-anon-or-publishable-key \
npm start
```

The PostgreSQL database must be running and accessible using `DATABASE_URL`.

## API Endpoints

| Method | Endpoint | Description | Authentication |
| ------ | -------- | ----------- | -------------- |
| POST | `/auth/signup` | Register a user | No |
| POST | `/auth/login` | Log in a user | No |
| POST | `/auth/logout` | Log out a user | Yes |
| GET | `/public/info` | Public information | No |
| GET | `/protected/profile` | Get the authenticated user's profile | Yes |
| GET | `/protected/dashboard` | Access the authenticated user's dashboard | Yes |
| GET | `/tasks` | Get all tasks | No |
| GET | `/tasks/:id` | Get a task by ID | No |
| POST | `/tasks` | Create a task | No |
| PUT | `/tasks/:id` | Update a task | No |
| DELETE | `/tasks/:id` | Delete a task | No |

### Example requests

Sign up:

```bash
curl -X POST http://localhost:3000/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"your-password"}'
```

Log in and receive access and refresh tokens:

```bash
curl -X POST http://localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"your-password"}'
```

Call a protected route with the returned JWT access token:

```bash
curl http://localhost:3000/protected/profile \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

Log out:

```bash
curl -X POST http://localhost:3000/auth/logout \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

Create a task:

```bash
curl -X POST http://localhost:3000/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"Complete assignment"}'
```

Get all tasks:

```bash
curl http://localhost:3000/tasks
```

Update a task:

```bash
curl -X PUT http://localhost:3000/tasks/1 \
  -H "Content-Type: application/json" \
  -d '{"title":"Study PostgreSQL","done":true}'
```

Delete a task:

```bash
curl -X DELETE http://localhost:3000/tasks/1
```

## Authentication

Supabase Auth manages user accounts and issues JWT access tokens.

Protected routes require an `Authorization` header:

```http
Authorization: Bearer YOUR_ACCESS_TOKEN
```

The authentication middleware verifies the bearer token with Supabase before allowing access to protected profile, dashboard, and logout routes.

## API Documentation

Swagger UI provides interactive API documentation and is available at `http://localhost:3000/docs`.

## Environment Variables

| Variable | Description |
| -------- | ----------- |
| `DATABASE_URL` | PostgreSQL connection URL. Set by Docker Compose for the API; required when running locally. |
| `SUPABASE_URL` | Supabase project URL. |
| `SUPABASE_KEY` | Supabase anon/publishable key. |
| `PORT` | API server port. Docker Compose uses port `3000`. |

## Database

PostgreSQL runs in its own container when using Docker Compose. The API creates the `tasks` table on startup and inserts sample tasks if the table is empty. The named volume `taskdata` preserves the database across container restarts.
