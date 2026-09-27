# 🚀 Welcome to the DevOps Internship Project

This wiki documents my progress through a structured DevOps internship. Over the course of the project, I transitioned a local Python application into a fully containerized, multi-service architecture using Docker and Docker Compose.

## 🏗️ Architecture Overview

The system runs on a private Docker network and consists of two main services:

* **Web Application (`app`)**: A Python FastAPI backend running on port 8000.
* **Database (`db`)**: A PostgreSQL 15 database running on port 5432.
* **Storage**: A Docker Volume (`pgdata`) ensures database records survive container restarts and deletions.

## 🛠️ Quick Start

To spin up the entire environment on your local machine:

1. Clone the repository: `git clone `
2. Copy the safe environment file: `cp .env.example .env`
3. Update the `.env` file with your local passwords.
4. Start the cluster: `sudo docker compose up -d`
5. Verify services are running: `sudo docker compose ps`

## 📚 Documentation Directory

* **[Troubleshooting Guide](link-to-your-troubleshooting.md)**: My personal lab notes on fixing port conflicts, missing environment variables, and the "Localhost Trap."
* **[Git Workflow](link-to-git-notes)**: Standard operating procedures for branching, committing, and Pull Requests.