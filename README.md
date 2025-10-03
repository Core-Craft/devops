# DevOps Configuration for Python Backend

This directory contains the Docker configuration to build and run the sample Python backend application for this project.

The backend is a minimal "Hello, World" API created with the FastAPI framework. The primary purpose is to provide a working example for the DevOps toolchain.

## Prerequisites

Before you begin, ensure you have the following installed on your system:
- Docker
- Docker Compose

## Usage

To build the Docker image and run the application using Docker Compose, navigate to the `devops` directory in your terminal and run:

```bash
docker-compose up --build
```
This command will:
1. Build the Docker image for the backend application based on the `Dockerfile`.
2. Start the container.
3. Map port 8000 on your host machine to port 80 in the container.

### Verification

After the containers are up and running, open your web browser and navigate to:
[http://localhost:8000](http://localhost:8000)

You should see a JSON response like this:
```json
{"Hello":"World"}
```

## Project Structure

This project is structured with the application code and the DevOps configuration in separate directories:

```
project/
├── devops/
│   ├── Dockerfile
│   └── docker-compose.yml
└── backend/
    ├── app/
    │   └── main.py
    └── requirements/
        └── dev.txt
```
This separation of concerns makes the project easier to manage and scale.