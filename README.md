News Feed Capstone (news_feed)

A Django and Django REST Framework (DRF) application backed by MariaDB (newsfeed_db) supporting role-based workflows across Reader, Journalist, and Editor users alongside Publisher organizations, curated newsletters, token/session authentication, and REST/webhook endpoints.

Table of Contents

Project Structure & Submission Files

Architecture & Domain Overview

Prerequisites

Local Setup (Virtual Environment)

Database Creation, Permissions & Environment Configuration
Database Migrations & Running the Server
Building the Sphinx Documentation

Running with Docker

Web & API Endpoints (news_feed)
Project Structure & Submission Files
Ensure all required submission and project files are present in the repository root:

capstone.txt — Required submission notes / repository and container reference file.

manage.py — Django command-line administrative utility.
requirements.txt — Pinned runtime and Sphinx documentation dependencies.
requirements-dev.txt — Pinned local development and linting tools (black, flake8).

Dockerfile & .dockerignore — Multi-stage container build configuration and build-context exclusions.

capstone/ — Project settings (settings.py), root URL routing (urls.py), 

ASGI/WSGI entry points, and package __init__.py.

news_feed/ — Core application models, views, serializers, permissions, forms, templates, tests, and committed database migrations (news_feed/migrations/).

docs/ — Sphinx documentation source (conf.py, index.rst, and module/guide .rst pages) and build configuration.

Architecture & Domain Overview

Custom User Model (news_feed.User): Extends AbstractUser with Role choices (reader, editor, journalist), publisher_subs, and journalist_subs. Automatically clears subscriptions when a user is not a reader and syncs users to matching Group records (Reader, Editor, Journalist).

Publisher Model (news_feed.Publisher): Represents news organizations with name, editors, and journalists, linked via foreign key from Article.

Article Model (news_feed.Article): Stores title, content, author, publisher, created_at, and approved (default=False), with can_approve_article permission and clean()/save() validation requiring a journalist author or publisher.

Newsletter Model (news_feed.Newsletter): Groups curated Article entries under title, description, created_at, and author.

Permissions & Serialization: Enforces role checks in ArticleRolePermission, is_editor_user, and is_journalist_user, and restricts approved changes in ArticleSerializer to editors.

Prerequisites

Python: 3.12+ (tested on Python 3.14)
Database: MariaDB Server running locally (or accessible over TCP)
Container Runtime (optional): Docker Desktop or Docker Engine
Local Setup (Virtual Environment)

Follow each step below in order, running one command at a time.

1. Create a Virtual Environment
Windows PowerShell:

python -m venv .venv

macOS / Linux:

python3 -m venv .venv

2. Activate the Virtual Environment
Windows PowerShell:

.\.venv\Scripts\Activate.ps1

macOS / Linux:

source .venv/bin/activate

3. Install Dependencies
Install runtime and documentation dependencies:

pip install -r requirements.txt

(Optional) Install local code-formatting and linting tools:

pip install -r requirements-dev.txt

Database Creation, Permissions & Environment Configuration

1. Create the MariaDB Database and User Permissions
Connect to your MariaDB server as an administrative user (for example, mysql -u root -p or mariadb -u root -p) and run the following SQL statements (replace 'your-db-password' with a strong password):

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
2. Configure Environment Variables
Set the required Django and database environment variables in your active terminal session before running Django commands (replace placeholder values with your own secrets):

Windows PowerShell

$env:DJANGO_DEBUG = "True"

$env:DJANGO_SECRET_KEY = "replace-with-a-secure-secret-key"

$env:DJANGO_ALLOWED_HOSTS = "127.0.0.1,localhost,[::1]"

$env:DB_NAME = "newsfeed_db"

$env:DB_USER = "newsfeed_user"

$env:DB_PASSWORD = "your-db-password"

$env:DB_HOST = "127.0.0.1"

$env:DB_PORT = "3306"

macOS / Linux

export DJANGO_DEBUG="True"

export DJANGO_SECRET_KEY="replace-with-a-secure-secret-key"

export DJANGO_ALLOWED_HOSTS="127.0.0.1,localhost,[::1]"

export DB_NAME="newsfeed_db"

export DB_USER="newsfeed_user"

export DB_PASSWORD="your-db-password"

export DB_HOST="127.0.0.1"

export DB_PORT="3306"

Database Migrations & Running the Server

Database migrations are already committed under news_feed/migrations/. Do not run python manage.py makemigrations unless you modify a model schema.

Run each command below in your activated virtual environment:

1. Apply Existing Database Migrations
python manage.py migrate

2. Run Django System Checks
python manage.py check

3. Run the Test Suite
h
python manage.py test

### 4. Start the Development Server

```bash
python manage.py runserver

Once started, open http://127.0.0.1:8000/ in your browser.

Building the Sphinx Documentation

Sphinx and sphinx-rtd-theme are included in requirements.txt so the documentation can be rebuilt cleanly from a fresh virtual environment.

1. Ensure Environment Variables Are Set
docs/conf.py initializes Django (django.setup()) to import project modules via autodoc. Make sure DJANGO_DEBUG="True" (or DJANGO_SECRET_KEY and DB_PASSWORD) is set in your terminal before building.

2. Clean and Rebuild HTML Documentation
Windows PowerShell:

cd docs
Remove-Item -Recurse -Force .\build -ErrorAction SilentlyContinue
sphinx-build -b html -W --keep-going . .\build\html

macOS / Linux:

cd docs

rm -rf build

sphinx-build -b html -W --keep-going . build/html

Open docs/build/html/index.html in a browser to view the generated documentation.

Running with Docker

1. Build the Docker Image
.dockerignore excludes .env, .git, .venv, and local SQLite files from the build context. Build the image from the project root:

docker build -t capstone-app .

2. Run the Docker Container

Create a local .env file (excluded from version control and Docker builds) containing DJANGO_DEBUG, DJANGO_SECRET_KEY, DJANGO_ALLOWED_HOSTS, DB_NAME, DB_USER, DB_PASSWORD, DB_HOST, and DB_PORT, then start the container
