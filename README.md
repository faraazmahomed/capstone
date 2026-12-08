# News Feed Capstone (`news_feed`)

A Django and Django REST Framework (DRF) application backed by MariaDB (`newsfeed_db`) supporting role-based workflows across **Reader**, **Journalist**, and **Editor** users alongside **Publisher** organizations, curated newsletters, token/session authentication, and REST/webhook endpoints.

## Table of Contents

- [Project Structure & Submission Files](#project-structure--submission-files)

- [Architecture & Domain Overview](#architecture--domain-overview)

- [Prerequisites](#prerequisites)

- [Local Setup (Virtual Environment)](#local-setup-virtual-environment)

- [Database Creation, Permissions & Environment Configuration](#database-creation-permissions--environment-configuration)

- [Database Migrations & Running the Server](#database-migrations--running-the-server)

- [Building the Sphinx Documentation](#building-the-sphinx-documentation)

- [Running with Docker](#running-with-docker)

- [Web & API Endpoints (`news_feed`)](#web--api-endpoints-news_feed)

---

## Project Structure & Submission Files

Ensure all required submission and project files are present:

- `capstone.txt` — Submission file containing the GitHub repository link.

- `manage.py` — Django command-line administrative utility.

- `requirements.txt` — Pinned runtime and Sphinx documentation dependencies.

- `Dockerfile` & `.dockerignore` — Multi-stage container build configuration and build-context exclusions.

- `capstone/` — Project settings (`settings.py`), root URL routing (`urls.py`), ASGI/WSGI entry points, and package `__init__.py`.

- `news_feed/` — Core application models, views, serializers, permissions, forms, templates, tests, and committed database migrations (`news_feed/migrations/`).

- `docs/` — Sphinx documentation source (`docs/source/conf.py`, `index.rst`, and module `.rst` pages) and build output (`docs/build/`).

---

## Architecture & Domain Overview

- **Custom User Model (`news_feed.User`)**: Extends `AbstractUser` with `Role` choices (`reader`, `editor`, `journalist`), `publisher_subs`, and `journalist_subs`. Automatically clears subscriptions when a user is not a reader and syncs users to matching `Group` records (`Reader`, `Editor`, `Journalist`).

- **Publisher Model (`news_feed.Publisher`)**: Represents news organizations with `name`, `editors`, and `journalists`, linked via foreign key from `Article`.

- **Article Model (`news_feed.Article`)**: Stores `title`, `content`, `author`, `publisher`, `created_at`, and `approved` (`default=False`), with `can_approve_article` permission and `clean()`/`save()` validation requiring a journalist author or publisher.

- **Newsletter Model (`news_feed.Newsletter`)**: Groups curated `Article` entries under `title`, `description`, `created_at`, and `author`.

- **Permissions & Serialization**: Enforces role checks in `ArticleRolePermission`, `is_editor_user`, and `is_journalist_user`, and restricts `approved` changes in `ArticleSerializer` to editors.

---

## Prerequisites

- **Python**: 3.12+ (tested on Python 3.14)

- **Database**: MariaDB Server running locally (or accessible over TCP)

- **Container Runtime** *(optional)*: Docker Desktop or Docker Engine

---

## Local Setup (Virtual Environment)

Follow each step below in order, running one command at a time.

### 1. Create a Virtual Environment

**Windows PowerShell:**

```powershell

python -m venv .venv

```

**macOS / Linux:**

```bash

python3 -m venv .venv

```

### 2. Activate the Virtual Environment

**Windows PowerShell:**

```powershell

.\.venv\Scripts\Activate.ps1

```

**macOS / Linux:**

```bash

source .venv/bin/activate

```

### 3. Install Dependencies

Install runtime and documentation dependencies:

```bash

pip install -r requirements.txt

```

---

## Database Creation, Permissions & Environment Configuration

### 1. Create the MariaDB Database and User Permissions

Connect to your MariaDB server as an administrative user (for example, `mysql -u root -p` or `mariadb -u root -p`) and run the following SQL statements (replace `'your-db-password'` with a strong password):

```sql

CREATE DATABASE IF NOT EXISTS newsfeed_db

    CHARACTER SET utf8mb4

    COLLATE utf8mb4_unicode_ci;

CREATE USER IF NOT EXISTS 'newsfeed_user'@'localhost'

    IDENTIFIED BY 'your-db-password';

CREATE USER IF NOT EXISTS 'newsfeed_user'@'127.0.0.1'

    IDENTIFIED BY 'your-db-password';

GRANT ALL PRIVILEGES ON newsfeed_db.* TO 'newsfeed_user'@'localhost';

GRANT ALL PRIVILEGES ON newsfeed_db.* TO 'newsfeed_user'@'127.0.0.1';

FLUSH PRIVILEGES;

```

### 2. Configure Environment Variables

Set the required Django and database environment variables in your active terminal session before running Django commands (replace placeholder values with your own secrets):

**Windows PowerShell:**

```powershell

$env:DJANGO_DEBUG = "True"

$env:DJANGO_SECRET_KEY = "replace-with-a-secure-secret-key"

$env:DJANGO_ALLOWED_HOSTS = "127.0.0.1,localhost,[::1]"

$env:DB_NAME = "newsfeed_db"

$env:DB_USER = "newsfeed_user"

$env:DB_PASSWORD = "your-db-password"

$env:DB_HOST = "127.0.0.1"

$env:DB_PORT = "3306"

```

**macOS / Linux:**

```bash

export DJANGO_DEBUG="True"

export DJANGO_SECRET_KEY="replace-with-a-secure-secret-key"

export DJANGO_ALLOWED_HOSTS="127.0.0.1,localhost,[::1]"

export DB_NAME="newsfeed_db"

export DB_USER="newsfeed_user"

export DB_PASSWORD="your-db-password"

export DB_HOST="127.0.0.1"

export DB_PORT="3306"

```

---

## Database Migrations & Running the Server

Database migrations are already committed under `news_feed/migrations/`. **Do not run `python manage.py makemigrations`** unless you modify a model schema.

Run each command below in your activated virtual environment:

### 1. Apply Existing Database Migrations

```bash

python manage.py migrate

```

### 2. Run Django System Checks

```bash

python manage.py check

```

### 3. Run the Test Suite

```bash

python manage.py test

```

### 4. Start the Development Server

```bash

python manage.py runserver

```

Once started, open `http://127.0.0.1:8000/` in your browser.

---

## Building the Sphinx Documentation

Sphinx and `sphinx-rtd-theme` are included in `requirements.txt` so the documentation can be rebuilt cleanly from a fresh virtual environment (`docs/source/conf.py` sets safe fallback defaults for `DJANGO_DEBUG` and `DJANGO_SECRET_KEY` when building).

### Clean and Rebuild HTML Documentation

**Windows PowerShell (from project root):**

```powershell

Remove-Item -Recurse -Force .\docs\build -ErrorAction SilentlyContinue

sphinx-build -b html -W --keep-going .\docs\source .\docs\build\html

```

**macOS / Linux (from project root):**

```bash

rm -rf docs/build

sphinx-build -b html -W --keep-going docs/source docs/build/html

```

Open `docs/build/html/index.html` in a browser to view the generated documentation.

---

## Running with Docker

### 1. Build the Docker Image

`.dockerignore` excludes `.env`, `.git`, `.venv`, and local SQLite files from the build context. Build the image from the project root:

```bash

docker build -t capstone-app .

```

### 2. Run the Docker Container

Create a local `.env` file (excluded from version control and Docker builds) containing `DJANGO_DEBUG`, `DJANGO_SECRET_KEY`, `DJANGO_ALLOWED_HOSTS`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, and `DB_PORT`, then start the container:

```bash

docker run --rm -p 8000:8000 --env-file .env capstone-app

```

Open `http://127.0.0.1:8000/` in your browser once the server starts.

---

## Web & API Endpoints (`news_feed`)

- **Web Interface (`/`)**: Role-based dashboards for Readers (subscriptions and approved articles), Journalists (drafting and managing articles/newsletters), and Editors (reviewing and approving pending articles).

- **REST API (`/api/`)**: Authenticated endpoints for listing, creating, updating, and approving articles and newsletters using DRF token/session authentication and role permissions.