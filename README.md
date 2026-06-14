# Strapi Application

A Headless CMS application built with [Strapi v5](https://strapi.io) and PostgreSQL.

## Prerequisites

Before you begin, ensure you have the following installed:
- [Node.js](https://nodejs.org/) (v20.0.0 or higher)
- [npm](https://www.npmjs.com/) (v6.0.0 or higher)
- [Docker](https://www.docker.com/) and Docker Compose (if you want to run the application in a containerized environment)

## Getting Started

### 1. Environment Setup

First, create your environment variables file. Copy the provided `.env.example` to `.env`:

```bash
cp .env.example .env
```

Make sure to review and update the variables in `.env` if necessary (e.g., database credentials or secrets).

### 2. Running the Project

You can run this project either via Docker (recommended for a quick start with the database) or locally using Node.js.

#### Option A: Running with Docker (Recommended)

To start the Strapi application along with a PostgreSQL database using Docker, simply run:

```bash
docker compose up --build -d
```

This will build the image and start both the `strapi` and `strapiDB` containers in the background. Your Strapi API will be accessible at `http://localhost:1337`.

To stop the containers:
```bash
docker compose down
```

#### Option B: Running Locally

If you prefer to run the application directly on your machine (you will need a PostgreSQL instance running):

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start the development server:**
   ```bash
   npm run develop
   ```
   This will start the Strapi application with auto-reload enabled. The admin panel is available at `http://localhost:1337/admin`.

## Useful Endpoints

Once the application is running, you can access the following services:

- **REST API:** [http://localhost:1337/api](http://localhost:1337/api) - The base URL for your content API.
- **Admin Panel:** [http://localhost:1337/admin](http://localhost:1337/admin) - The dashboard to manage your content, users, and configure the application.
- **Swagger Documentation:** [http://localhost:1337/documentation](http://localhost:1337/documentation) - Interactive API documentation (Swagger/OpenAPI) provided by the Strapi documentation plugin.

## Available Scripts

In the project directory, you can run:

### `npm run develop`
Starts your Strapi application in development mode with auto-reload enabled. Recommended for local development.

### `npm run start`
Starts your Strapi application with auto-reload disabled. Recommended for production.

### `npm run build`
Builds your admin panel. This is required before running `npm run start` if you have made changes to the admin panel UI.

### `npm run console`
Starts the interactive Strapi console.

## Project Structure

- `config/` - Contains the server, database, and admin configurations.
- `src/` - The main directory for the Strapi application logic (APIs, components, plugins, etc.).
- `public/` - Publicly accessible files (like uploads).
- `database/` - Contains database migrations and seeds.
- `docker-compose.yml` - Docker configuration for the application and database.
- `Dockerfile` - Instructions for building the Strapi Docker image.

## Built With

- **Strapi** (v5.47.1)
- **PostgreSQL**
- **Node.js**
- **Docker**
