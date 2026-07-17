# File Vault

A full-stack file management application built with React and Django, designed for efficient, secure file handling and storage.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Python](https://img.shields.io/badge/python-3.9%2B-blue.svg)
![Node](https://img.shields.io/badge/node-18.x-brightgreen.svg)
![Docker](https://img.shields.io/badge/docker-ready-2496ED.svg)

---

## Table of Contents

- [Overview](#overview)
- [Technology Stack](#-technology-stack)
- [Prerequisites](#-prerequisites)
- [Installation & Setup](#%EF%B8%8F-installation--setup)
- [Accessing the Application](#-accessing-the-application)
- [API Documentation](#-api-documentation)
- [Project Structure](#%EF%B8%8F-project-structure)
- [Development Features](#-development-features)
- [Documentation](#-documentation)
- [Troubleshooting](#-troubleshooting)
- [Submission Instructions](#-project-submission-instructions)

---

## Overview

File Vault provides a clean, reliable interface for uploading, organizing, and retrieving files. It pairs a Django REST API backend with a modern React/TypeScript frontend, and ships fully containerized for a one-command local setup.

## 🚀 Technology Stack

### Backend

| Component    | Technology            |
| ------------ | --------------------- |
| Framework    | Django 4.x            |
| API          | Django REST Framework |
| Database     | SQLite (development)  |
| App Server   | Gunicorn              |
| Static Files | WhiteNoise            |

### Frontend

| Component     | Technology                   |
| ------------- | ---------------------------- |
| Framework     | React 18 + TypeScript        |
| Data Fetching | TanStack Query (React Query) |
| HTTP Client   | Axios                        |
| Styling       | Tailwind CSS                 |
| Icons         | Heroicons                    |

### Infrastructure

- Docker & Docker Compose
- Local file storage with volume mounting

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Docker** 20.10.x or higher, and **Docker Compose** 2.x or higher
- **Node.js** 18.x or higher _(for local development)_
- **Python** 3.9 or higher _(for local development)_

## 🛠️ Installation & Setup

### Option A: Docker (Recommended)

```bash
docker-compose up --build
```

That's it — the frontend, backend, and database will be built and started automatically.

### Option B: Local Development Setup

#### Backend Setup

```bash
# 1. Create and activate a virtual environment
cd backend
python -m venv venv
source venv/bin/activate      # On Windows: venv\Scripts\activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Create necessary directories
mkdir -p media staticfiles data

# 4. Run migrations
python manage.py migrate

# 5. Start the development server
python manage.py runserver
```

#### Frontend Setup

```bash
# 1. Install dependencies
cd frontend
npm install
```

Create a `.env.local` file in the `frontend/` directory:

```env
REACT_APP_API_URL=http://localhost:8000/api
```

```bash
# 2. Start the development server
npm start
```

## 🌐 Accessing the Application

| Service              | URL                       |
| -------------------- | ------------------------- |
| Frontend Application | http://localhost:3000     |
| Backend API          | http://localhost:8000/api |

## 📝 API Documentation

### File Management Endpoints

#### List Files

```
GET /api/files/
```

Returns a list of all uploaded files, including metadata (name, size, type, upload date).

#### Upload File

```
POST /api/files/
```

Uploads a new file.

- **Request:** Multipart form data with a `file` field
- **Response:** File metadata, including ID and upload status

#### Get File Details

```
GET /api/files/<file_id>/
```

Retrieves complete metadata for a specific file.

#### Delete File

```
DELETE /api/files/<file_id>/
```

Removes a file from the system.

- **Response:** `204 No Content` on success

#### Download File

Files are accessed directly via the file URL provided in their metadata.

## 🗄️ Project Structure

```
project-root/
├── backend/                 # Django backend
│   ├── files/                # Main application
│   │   ├── models.py           # Data models
│   │   ├── views.py            # API views
│   │   ├── urls.py             # URL routing
│   │   └── serializers.py      # Data serialization
│   ├── core/                 # Project settings
│   └── requirements.txt      # Python dependencies
├── frontend/                # React frontend
│   ├── src/
│   │   ├── components/         # React components
│   │   ├── services/           # API services
│   │   └── types/               # TypeScript types
│   └── package.json          # Node.js dependencies
└── docker-compose.yml       # Docker composition
```

## 🔧 Development Features

- Hot reloading for both frontend and backend
- React Query DevTools for debugging data fetching
- TypeScript for a safer, more productive development experience
- Tailwind CSS for rapid, consistent UI development

## 📚 Documentation

Detailed documentation is available in the `docs/` directory:

- [Requirements](docs/REQUIREMENTS.md)
- [System Design](docs/DESIGN.md)
- [Verification Guide](docs/VERIFICATION.md)
- [Execution Steps](docs/EXECUTION.md)

## 🐛 Troubleshooting

<details>
<summary><strong>Port Conflicts</strong></summary>

If ports `3000` or `8000` are already in use, either update `docker-compose.yml` or run on alternate ports:

```bash
# Frontend
npm start -- --port 3001

# Backend
python manage.py runserver 8001
```

</details>

<details>
<summary><strong>File Upload Issues</strong></summary>

- Maximum file size is **10MB**
- Ensure the `media` directory has proper write permissions
- Check the browser's network tab for detailed error messages
</details>

<details>
<summary><strong>Database Issues</strong></summary>

To reset the local database:

```bash
rm backend/data/db.sqlite3
python manage.py migrate
```
