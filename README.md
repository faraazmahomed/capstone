# News Feed Capstone (`news_feed`)

A Django and Django REST Framework (DRF) application backed by MariaDB (`newsfeed_db`) supporting role-based workflows across **Reader**, 
**Journalist**, and **Editor** users alongside **Publisher** organizations, curated newsletters, token/session authentication, and REST/webhook endpoints.

---

## Table of Contents

- [Architecture & Domain Overview](#architecture--domain-overview)
- [Prerequisites](#prerequisites)
- [Local Setup (Virtual Environment)](#local-setup-virtual-environment)
- [Database & Environment Configuration](#database--environment-configuration)
- [Database Migrations & Running the Server](#database-migrations--running-the-server)
- [Running with Docker](#running-with-docker)
- [Web & API Endpoints (`news_feed`)](#web--api-endpoints-news_feed)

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

### 3. Install Project Dependencies

```bash
pip install -r requirements.txt
```

---

## Database & Environment Configuration

1. Ensure the MariaDB service is running and that the `newsfeed_db` database (`utf8mb4` / `utf8mb4_unicode_ci`) exists with privileges granted to `newsfeed_user` on `localhost` and `127.0.0.1`.

2. Set the required database environment variables in your active terminal session before running Django commands (replace `your-db-password` with your actual database password).

### Windows PowerShell Environment Variables

Set the database name:

```powershell
$env:DB_NAME = "newsfeed_db"
```

Set the database user:

```powershell
$env:DB_USER = "newsfeed_user"
```

Set the database password:

```powershell
$env:DB_PASSWORD = "your-db-password"
```

Set the database host:

```powershell
$env:DB_HOST = "127.0.0.1"
```

Set the database port:

```powershell
$env:DB_PORT = "3306"
```

### macOS / Linux Environment Variables

Set the database name:

```bash
export DB_NAME="newsfeed_db"
```

Set the database user:

```bash
export DB_USER="newsfeed_user"
```

Set the database password:

```bash
export DB_PASSWORD="your-db-password"
```

Set the database host:

```bash
export DB_HOST="127.0.0.1"
```

Set the database port:

```bash
export DB_PORT="3306"
```

---

## Database Migrations & Running the Server

Run each Django command individually in your activated virtual environment.

### 1. Create Database Migrations

```bash
python manage.py makemigrations
```

### 2. Apply Database Migrations

```bash
python manage.py migrate
```

### 3. Run Django System Checks

```bash
python manage.py check
```

### 4. Run the Test Suite

```bash
python manage.py test
```

### 5. Start the Development Server

```bash
python manage.py runserver
```

Once started, open `http://127.0.0.1:8000/` in your browser.

---

## Running with Docker

### 1. Build the Docker Image

```bash
docker build -t capstone-app .
```

### 2. Run the Docker Container

Ensure you have a local `.env` file (excluded from version control) containing your `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, and `DB_PORT` values, then start the container:

```bash
docker run --rm -p 8000:8000 --env-file .env capstone-app
```

---

## Web & API Endpoints (`news_feed`)

### Web Views

- `GET /register/` (`register_reader`) — Register a reader account and log in.

- `GET /` (`article_list`) — View approved articles (or all articles for editors/managers).

- `GET, POST /articles/new/` (`article_create`) — Create a new article (`add_article` permission).

- `GET /articles/review/` (`article_review_list`) — Review pending and all articles (editors only).

- `POST /articles/<int:pk>/approve/` (`article_approve`) — Approve an article (editors only).

- `GET /newsletters/` (`newsletter_list`) — List newsletters (`view_newsletter` permission).

- `GET, POST /newsletters/new/` (`newsletter_create`) — Create a newsletter (`add_newsletter` permission).

### REST & Webhook APIs

- `POST /api/token/` (`TokenLoginView`) — Authenticate with username and password to retrieve a DRF auth token.

- `GET, POST /api/articles/` (`ArticleListCreateAPIView`) — List approved articles or create an article (journalists only on `POST`).

- `GET /api/articles/subscribed/` (`SubscribedArticlesAPIView`) — List approved articles from `publisher_subs` and `journalist_subs` for the authenticated user.

- `GET, PUT, DELETE /api/articles/<int:pk>/` (`ArticleDetailAPIView`) — Retrieve, update, or delete an article subject to `ArticleRolePermission`.

- `POST /api/approved/` (`approved_article_api`) — JSON webhook receiver for approved article payloads.
