# Task CRUD API

A simple REST API built using **Node.js**, **Express.js**, and **SQLite** that performs CRUD operations on tasks. The API is documented using **Swagger UI**.

## Why SQLite?

SQLite stores the database in a single file, needs no separate database server or setup, and keeps task data between application restarts.

## Database

The database file is `tasks.db` in the project directory when the server is started from the project root. It is created automatically when the server starts, and the `tasks` table is created if it does not already exist. The file is listed in `.gitignore`, so each fresh clone starts with its own database file; the app adds sample tasks when the database is empty.


## Requirements

* Node.js
* npm

## Installation

1. Install dependencies:

```bash
npm install
```

2. Start the project:

```bash
npm start
```

The API runs at `http://localhost:3000`.

## API Endpoints

| Method | Endpoint     | Description       |
| ------ | ------------ | ----------------- |
| GET    | `/tasks`     | Get all tasks     |
| GET    | `/tasks/:id` | Get a task by ID  |
| POST   | `/tasks`     | Create a new task |
| PUT    | `/tasks/:id` | Update a task     |
| DELETE | `/tasks/:id` | Delete a task     |

## Swagger Documentation

After starting the server, open:

```text
http://localhost:3000/docs
```

You can test all API endpoints using Swagger UI's **Try it out** feature.

## Stage 4 SQL Example

The following query retrieves all tasks, as used by the `GET /tasks` endpoint:

```sql
SELECT * FROM tasks;
```


