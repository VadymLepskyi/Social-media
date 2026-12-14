# Social Media

A full-stack social media application for tennis communities, built with React, ASP.NET Core, PostgreSQL, Keycloak, and MinIO.

## Features

- Keycloak-based authentication and logout
- Automatic synchronization of authenticated users
- Editable user profiles with avatar uploads
- Personal and public news feeds
- User posts and community posts
- Skill-level communities
- Profile pages for individual users
- PostgreSQL persistence with Entity Framework Core migrations
- MinIO object storage for profile images

## Tech Stack

- **Frontend:** React 19, TypeScript, React Router, Tailwind CSS
- **Backend:** ASP.NET Core 8, Entity Framework Core, Npgsql
- **Database:** PostgreSQL 15
- **Authentication:** Keycloak 26
- **Object storage:** MinIO
- **Containerization:** Docker Compose

## Project Structure

```text
Social-media/
├── backend/                 # ASP.NET Core Web API
│   ├── API/Controllers/     # REST API controllers
│   ├── Application/         # Interfaces and application services
│   ├── Domain/              # Entities and enums
│   ├── Infrastructure/      # Database context and repositories
│   └── Migrations/          # Entity Framework migrations
├── frontend/                # React application
│   └── src/
│       ├── components/      # Reusable UI components
│       ├── hooks/           # API and state hooks
│       └── pages/           # Application pages
├── keycloak-theme/          # Custom Padel/Keycloak theme
└── docker-compose.yml       # Infrastructure services
```

## Prerequisites

- .NET 8 SDK
- Node.js and npm
- Docker Desktop with Docker Compose
- EF Core CLI tools (optional, for migrations):

```bash
dotnet tool install --global dotnet-ef
```

## Quick Start

### 1. Start infrastructure services

From the repository root:

```bash
docker compose up -d
```

This starts:

| Service | URL | Credentials |
|---|---|---|
| PostgreSQL | `localhost:5432` | `padel_user` / `mypassword` |
| Keycloak database | `localhost:5433` | `keycloak_user` / `mypassword` |
| Keycloak | http://localhost:8080 | `admin` / `admin` |
| MinIO API | http://localhost:9000 | `minioadmin` / `minioadmin` |
| MinIO console | http://localhost:9001 | `minioadmin` / `minioadmin` |

### 2. Configure Keycloak

Open http://localhost:8080 and sign in with the administrator credentials.

Create:

1. A realm named **`Tennis App`**.
2. A public OpenID Connect client named **`myclient`**.
3. Valid redirect URI: `http://localhost:3000/*`.
4. Valid web origin: `http://localhost:3000`.

The application expects tokens from this realm and client configuration.

### 3. Apply database migrations

```bash
cd backend
dotnet ef database update
```

The backend connects to PostgreSQL using the configuration in `backend/appsettings.json`:

```text
Database: socialMediaDatabase
User: padel_user
Password: mypassword
Port: 5432
```

### 4. Start the backend

```bash
cd backend
dotnet run
```

The API is available at http://localhost:5145.

### 5. Start the frontend

In a second terminal:

```bash
cd frontend
npm install
npm start
```

The frontend is available at http://localhost:3000.

## Main Routes

### Frontend

| Route | Description |
|---|---|
| `/` | Tennis news and public posts |
| `/profile` | Current user's profile |
| `/profile/edit` | Edit profile and upload an avatar |
| `/profile/:userId` | Another user's profile |
| `/community` | Community news and posts |

### Backend API

| Area | Example endpoints |
|---|---|
| Users | `POST /api/users/sync` |
| User profiles | `GET /api/userprofile/me`, `GET /api/userprofile/{userId}`, `POST /api/userprofile/updateProfile` |
| User posts | `POST /api/userpost/createPost`, `GET /api/userpost/retrievePosts`, `GET /api/userpost/retrieveUsersPosts` |
| Community posts | `POST /api/communitypost/createPost`, `GET /api/communitypost/retrieveUsersPosts` |

Most endpoints require a valid bearer token issued by Keycloak.

## Development Notes

- The backend uses CORS policy `AllowFrontend`, which allows requests from `http://localhost:3000`.
- Frontend API URLs and Keycloak settings are currently configured for local development.
- MinIO automatically creates the `user-profile-images` bucket and stores uploaded avatars.
- Uploaded image URLs use `http://localhost:9000`.
- Development credentials and URLs are suitable for local use only. Replace them before deploying.

## Useful Commands

### Backend

```bash
cd backend
dotnet restore
dotnet build
dotnet run
dotnet ef migrations add MigrationName
dotnet ef database update
```

### Frontend

```bash
cd frontend
npm install
npm start
npm test
npm run build
```

### Infrastructure

```bash
docker compose up -d
docker compose ps
docker compose down
docker compose down -v
```

> `docker compose down -v` deletes the PostgreSQL and MinIO volumes and permanently removes their local data.

## Stopping the Application

Stop the frontend and backend with `Ctrl+C`, then stop infrastructure containers:

```bash
docker compose down
```