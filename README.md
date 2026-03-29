# GameAssetManager 2

> Digital asset management system for game studios with version control

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
C++, SDL2, SQLite, CMake

## 🏗️ Architecture
Backend service with C++, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/gameassetmanager-2
cd gameassetmanager-2

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
