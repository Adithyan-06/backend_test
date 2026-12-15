# Task Management API

A REST API for managing tasks, built with **Node.js**, **Express**, and **PostgreSQL**. Docker Compose runs the API and database together.

## Features

- Create, list, retrieve, update, and delete tasks.
- Store task data in PostgreSQL.
- Initialize the `tasks` table automatically and add sample tasks when it is empty.
- Use parameterized SQL queries.
- Persist database data in a Docker named volume.
- Explore the API with Swagger UI.

## Requirements

- Docker with the Compose plugin

## Run with Docker Compose

Start the API and database from the project directory:

```bash
docker compose up --build
```

The API is available at `http://localhost:3000`. Swagger UI is at `http://localhost:3000/docs`.

Compose starts PostgreSQL 16 and waits for its health check before starting the API. The database is configured with the `tasks` database and a `taskdata` named volume. No `.env` file is needed for this setup; Compose sets `DATABASE_URL` for the API.

Stop the containers:

```bash
docker compose down
```

The `taskdata` volume keeps the database contents when containers are stopped or recreated. To delete the database data as well, run:

```bash
docker compose down --volumes
```

## Run locally

For running the API with Node.js instead of Docker, install dependencies and provide a PostgreSQL connection string in `DATABASE_URL`:

```bash
npm install
DATABASE_URL=postgres://postgres:dev@localhost:5432/tasks npm start
```

The PostgreSQL database must be running and accessible using that connection string.

## API Endpoints

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| GET | `/tasks` | Get all tasks |
| GET | `/tasks/:id` | Get a task by ID |
| POST | `/tasks` | Create a task |
| PUT | `/tasks/:id` | Update a task |
| DELETE | `/tasks/:id` | Delete a task |

### Example requests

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

## Environment Variables

| Variable | Description |
| -------- | ----------- |
| `DATABASE_URL` | PostgreSQL connection URL. Set by Docker Compose for the API; required when running locally. |

## Database

PostgreSQL runs in its own container when using Docker Compose. The API creates the `tasks` table on startup and inserts sample tasks if the table is empty. The named volume `taskdata` preserves the database across container restarts.
