---
title: "Project Tracker API Tutorial"
date: 2026-12-11
description: "Every endpoint of my Laravel REST API, with a request and a response"
draft: false
---

My Project 1 API for projects and their tasks, rebuilt with Laravel. It runs in Docker on
`http://localhost:8000` (see [Docker Deployment](/projects/docker-deployment/)).

## Endpoints

| # | Method | Endpoint | Token |
|---|---|---|:---:|
| 1 | GET | /api/projects | |
| 2 | GET | /api/projects/{id} | |
| 3 | POST | /api/projects | |
| 4 | PUT | /api/projects/{id} | |
| 5 | DELETE | /api/projects/{id} | * |
| 6 | GET | /api/projects/{id}/tasks | |
| 7 | GET | /api/tasks/{id} | |
| 8 | POST | /api/projects/{id}/tasks | |
| 9 | PUT | /api/tasks/{id} | |
| 10 | DELETE | /api/tasks/{id} | * |
| - | POST | /api/login | |
| - | POST | /api/logout | * |

**projects**: `id`, `name`, `description`. **tasks**: `id`, `project_id`, `title`, `status` (`todo`, `in_progress`, `done`), `due_date`.
Deleting a project also deletes its tasks.

## Login

```bash
curl -X POST http://localhost:8000/api/login \
  -H "Accept: application/json" -H "Content-Type: application/json" \
  -d '{"email":"demo@projecttracker.test","password":"demo-password"}'
```

```json
{
  "message": "Login successful",
  "token": "1|Xk3v9...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "user": "Demo User"
}
```

Send the token on the `*` endpoints: `-H "Authorization: Bearer $TOKEN"`.
No token or a wrong token returns `401` `{"message":"Unauthenticated."}`.

## 1. GET /api/projects

```bash
curl -H "Accept: application/json" http://localhost:8000/api/projects
```

```json
{
  "success": true,
  "data": [
    { "id": 1, "name": "Website Redesign", "description": "Refresh the company landing page", ... },
    { "id": 2, "name": "Mobile App", "description": "Build the first version of the iOS app", ... }
  ],
  "count": 2
}
```

## 2. GET /api/projects/{id}

```bash
curl -H "Accept: application/json" http://localhost:8000/api/projects/1
```

```json
{
  "success": true,
  "data": {
    "id": 1,
    "name": "Website Redesign",
    "description": "Refresh the company landing page",
    "created_at": "2026-12-12T00:52:38.000000Z",
    "updated_at": "2026-12-12T00:52:38.000000Z"
  }
}
```

An unknown id returns `404`.

## 3. POST /api/projects

```bash
curl -X POST http://localhost:8000/api/projects \
  -H "Accept: application/json" -H "Content-Type: application/json" \
  -d '{"name":"Marketing Plan","description":"Q1 campaign ideas"}'
```

```json
{
  "success": true,
  "message": "Project created",
  "data": { "id": 3, "name": "Marketing Plan", "description": "Q1 campaign ideas", ... }
}
```

`name` is required. Missing it returns `422` `{"message":"The name field is required.",...}`.

## 4. PUT /api/projects/{id}

```bash
curl -X PUT http://localhost:8000/api/projects/3 \
  -H "Accept: application/json" -H "Content-Type: application/json" \
  -d '{"name":"Marketing Plan 2027","description":"Updated campaign ideas"}'
```

```json
{
  "success": true,
  "message": "Project updated",
  "data": { "id": 3, "name": "Marketing Plan 2027", "description": "Updated campaign ideas", ... }
}
```

## 5. DELETE /api/projects/{id} *

```bash
curl -X DELETE http://localhost:8000/api/projects/3 \
  -H "Accept: application/json" -H "Authorization: Bearer $TOKEN"
```

```json
{
  "success": true,
  "message": "Project deleted",
  "data": { "id": 3, "name": "Marketing Plan 2027", ... }
}
```

## 6. GET /api/projects/{id}/tasks

```bash
curl -H "Accept: application/json" http://localhost:8000/api/projects/1/tasks
```

```json
{
  "success": true,
  "data": [
    { "id": 1, "project_id": 1, "title": "Create wireframes", "status": "done", "due_date": "2026-10-01", ... },
    { "id": 2, "project_id": 1, "title": "Write landing page copy", "status": "in_progress", "due_date": "2026-10-15", ... }
  ],
  "count": 2
}
```

## 7. GET /api/tasks/{id}

```bash
curl -H "Accept: application/json" http://localhost:8000/api/tasks/2
```

```json
{
  "success": true,
  "data": {
    "id": 2,
    "project_id": 1,
    "title": "Write landing page copy",
    "status": "in_progress",
    "due_date": "2026-10-15",
    ...
  }
}
```

## 8. POST /api/projects/{id}/tasks

```bash
curl -X POST http://localhost:8000/api/projects/3/tasks \
  -H "Accept: application/json" -H "Content-Type: application/json" \
  -d '{"title":"Draft social posts","status":"todo","due_date":"2026-11-15"}'
```

```json
{
  "success": true,
  "message": "Task created",
  "data": { "id": 4, "project_id": 3, "title": "Draft social posts", "status": "todo", "due_date": "2026-11-15", ... }
}
```

`title` is required. A bad `status` returns `422`.

## 9. PUT /api/tasks/{id}

```bash
curl -X PUT http://localhost:8000/api/tasks/4 \
  -H "Accept: application/json" -H "Content-Type: application/json" \
  -d '{"title":"Draft social posts","status":"done","due_date":"2026-11-15"}'
```

```json
{
  "success": true,
  "message": "Task updated",
  "data": { "id": 4, "project_id": 3, "title": "Draft social posts", "status": "done", ... }
}
```

## 10. DELETE /api/tasks/{id} *

```bash
curl -X DELETE http://localhost:8000/api/tasks/4 \
  -H "Accept: application/json" -H "Authorization: Bearer $TOKEN"
```

```json
{
  "success": true,
  "message": "Task deleted",
  "data": { "id": 4, "project_id": 3, "title": "Draft social posts", ... }
}
```

## Logout *

```bash
curl -X POST http://localhost:8000/api/logout \
  -H "Accept: application/json" -H "Authorization: Bearer $TOKEN"
```

```json
{
  "message": "Logged out"
}
```
