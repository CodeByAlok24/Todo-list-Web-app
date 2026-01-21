# Todo List Application

[![Node.js](https://img.shields.io/badge/Node.js-22--alpine-green?logo=node.js)](https://nodejs.org/)
[![Docker](https://img.shields.io/badge/Docker-Compose-blue?logo=docker)](https://www.docker.com/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-orange?logo=mysql)](https://www.mysql.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Description

A full-stack **Todo List Application** built with Node.js and Express.js, featuring a React-based frontend. This application allows users to create, read, update, and delete todo items with persistent storage using MySQL or SQLite databases. Containerized with Docker for easy deployment and development.

### Key Features

-   ✅ **CRUD Operations** - Create, Read, Update, and Delete todo items
-   🗄️ **Dual Database Support** - MySQL for production, SQLite for local development
-   🐳 **Docker Ready** - Fully containerized with Docker Compose
-   ⚡ **Hot Reload** - Development server with Nodemon for instant code changes
-   🎨 **Modern UI** - React-based frontend with Bootstrap styling
-   🔄 **RESTful API** - Clean API endpoints for todo management
-   🧪 **Test Suite** - Jest-based testing for routes and persistence

## Tech Stack

| Component        | Technology             |
| ---------------- | ---------------------- |
| Backend          | Node.js, Express.js    |
| Frontend         | React, Bootstrap       |
| Database         | MySQL 8.0 / SQLite     |
| Containerization | Docker, Docker Compose |
| Testing          | Jest                   |
| Dev Tools        | Nodemon, Prettier      |

## Prerequisites

-   [Docker Desktop](https://www.docker.com/products/docker-desktop) (Mac/Windows) or [Docker Engine](https://docs.docker.com/engine/install/) + [Docker Compose](https://docs.docker.com/compose/install/) (Linux)
-   [Node.js](https://nodejs.org/) v18+ (for local development without Docker)

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/dockersamples/todo-list-app
cd todo-list-app
```

### Run with Docker (Recommended)

```bash
# Using Docker Compose v2 (newer)
docker compose up -d --build

# OR using Docker Compose v1 (standalone)
docker-compose up -d --build
```

### Run Locally (Without Docker)

```bash
# Install dependencies
npm install

# Start development server (uses SQLite)
npm run dev
```

## Verify Installation

### Check Running Containers

```bash
docker compose ps
```

Expected output:

```
NAME                    IMAGE            COMMAND                  SERVICE   STATUS          PORTS
todo-list-app-app-1     node:22-alpine   "docker-entrypoint.s…"   app       Up              127.0.0.1:3000->3000/tcp
todo-list-app-mysql-1   mysql:8.0        "docker-entrypoint.s…"   mysql     Up              3306/tcp, 33060/tcp
```

### View Logs

```bash
docker compose logs -f app
```

## Access the Application

🌐 Open your browser and navigate to: **[http://localhost:3000](http://localhost:3000)**

## API Endpoints

| Method | Endpoint     | Description            |
| ------ | ------------ | ---------------------- |
| GET    | `/items`     | Get all todo items     |
| POST   | `/items`     | Create a new todo item |
| PUT    | `/items/:id` | Update a todo item     |
| DELETE | `/items/:id` | Delete a todo item     |

## Project Structure

```
todo-list-app/
├── src/
│   ├── index.js              # Application entry point
│   ├── persistence/          # Database layer (MySQL/SQLite)
│   ├── routes/               # API route handlers
│   └── static/               # Frontend assets (HTML, CSS, JS)
├── spec/                     # Test files
├── compose.yaml              # Docker Compose configuration
├── Dockerfile                # Docker build instructions
├── package.json              # Node.js dependencies
└── README.md                 # This file
```

## Development Commands

```bash
# Run tests
npm test

# Format code
npm run prettify

# View container logs
docker compose logs -f

# Stop containers
docker compose down

# Stop and remove volumes
docker compose down -v
```

## Environment Variables

| Variable         | Description         | Default |
| ---------------- | ------------------- | ------- |
| `MYSQL_HOST`     | MySQL host          | mysql   |
| `MYSQL_USER`     | MySQL username      | root    |
| `MYSQL_PASSWORD` | MySQL password      | secret  |
| `MYSQL_DB`       | MySQL database name | todos   |

## Contributing

Contributions are welcome! Please read our [Contributing Guidelines](CONTRIBUTING.md) before submitting a pull request.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

-   [Docker Samples](https://github.com/dockersamples) - Original project template
-   [Node.js](https://nodejs.org/) - JavaScript runtime
-   [Express.js](https://expressjs.com/) - Web framework
