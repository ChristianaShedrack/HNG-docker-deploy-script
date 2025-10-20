# Dockerized Quote API Deployment

## Description
This repository contains a production-grade Bash script (`deploy.sh`) that automates the setup, deployment, and configuration of a Dockerized Flask application on a remote Linux server with Nginx as a reverse proxy.

The Flask app provides a simple quotes API.

---

## Prerequisites
- Git installed locally
- GitHub repository access with a Personal Access Token (PAT)
- SSH access to a remote Linux server
- Ports 22 (SSH) and 80 (HTTP) open on the server
- No need to manually install Docker, Docker Compose, or Nginx — the script handles this

---

## Deployment Instructions

1. Make the script executable:
```bash
chmod +x deploy.sh
