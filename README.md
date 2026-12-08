# Team Project Manager

Spring Boot REST API for project, membership, and task management, with JWT authentication and role-based authorization.

## Tech stack

* Java 21
* Spring Boot 4.0.1
* Spring Security
* JJWT 0.13.0
* Spring Data JPA / Hibernate
* PostgreSQL
* Flyway
* Docker
* Maven
* JUnit, Mockito, MockMvc, H2

## Features

* User registration and login with JWT authentication.
* Project creation, retrieval, listing, and deletion.
* Project membership management with OWNER, ADMIN, and MEMBER roles.
* Role-based authorization.
* Task creation with an initial TODO status.
* Versioned database migrations.
* Unit and integration tests.

Current scope: Task listing, updating, assignment, and deletion are not exposed as API operations.

## Architecture

The application follows a layered, feature-oriented structure:

* Controllers: HTTP endpoints.
* Services: Business logic and authorization.
* Repositories: Data access through Spring Data JPA.
* Security: JWT processing and request authentication.
* DTOs: API request and response models.
* Migrations: SQL files in src/main/resources/db/migration.

## API

Registration and login are public. All other endpoints require a bearer token.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/register` | Register a user |
| POST | `/auth/login` | Authenticate a user | 
| POST | `/projects` | Create a project |
| GET | `/projects` | List accessible projects |
| GET | `/projects/{id}` | Retrieve a project |
| DELETE | `/projects/{id}` | Delete a project |
| POST | `/projects/{projectId}/members` | Add a member |
| DELETE | `/projects/{projectId}/members/{userId}` | Remove a member |
| POST | `/projects/{projectId}/tasks` | Create a task |

Protected requests require:

`Authorization: Bearer <token>`

# Getting started

## Prerequisites

* Debian or Ubuntu
* Docker Engine
* Docker Compose plugin
* Git

Maven is included through the Maven Wrapper.
PostgreSQL runs in a docker container.

## 1. Install dependencies

```bash
sudo apt update
sudo apt install -y git
```

Install Docker Engine and the Compose plugin by following the official [Docker Engine installation instructions on Debian](https://docs.docker.com/engine/install/debian).

Verify the installation:
```bash
sudo docker version
sudo docker compose version
```

## 2. Clone the repository

```bash
git clone https://github.com/croookie/project-manager.git
cd project-manager
```

## 3. Configure environment variables

Run:
```bash
cp .env.example .env
```

Edit `.env` accordingly.

## 4. Build and start the application

```bash
sudo docker compose up --build -d
```
This builds the application image and starts the Spring Boot application
and PostgreSQL. On startup, Flyway applies pending migrations from
`src/main/resources/db/migration` before Hibernate validates the schema.

The application is available at `http://localhost:8080`.

PostgreSQL is accessible internally through the Docker network and is not published to the host.

## Tests

Run the test suite:

```bash
./mvnw test
```

Or run the full Maven verification lifecycle:

```bash
./mvnw clean verify
```

Tests use the test Spring profile and an in-memory H2 database. Integration tests use MockMvc; service unit tests use Mockito.

## Project structure

```
src/
├── main/
│   ├── java/com/max/team_project_manager/
│   │   ├── auth/
│   │   ├── common/
│   │   ├── exception/
│   │   ├── membership/
│   │   ├── project/
│   │   ├── security/
│   │   ├── task/
│   │   └── user/
│   └── resources/
│       ├── db/migration/
│       └── application.properties
└── test/
    ├── java/
    └── resources/
        └── application.properties

```

# Configuration

* Database credentials and JWT secrets should be supplied through environment variables and never committed to the repository.
