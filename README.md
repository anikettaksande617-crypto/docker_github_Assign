# Full Stack Docker Application

## Project Overview

This project demonstrates a full-stack application using:

* Frontend: Node.js + Express
* Backend: Flask (Python)
* Containerization: Docker
* Multi-container orchestration: Docker Compose

The frontend provides a contact form that sends user data to the Flask backend. The backend processes the data and returns a JSON response, which is displayed on the frontend.

---

## Project Structure

```text
FullStack_Docker/
│
├── backend/
│   ├── app.py
│   ├── requirements.txt
│   ├── Dockerfile
│   └── .dockerignore
│
├── frontend/
│   ├── views/
│   │   └── index.ejs
│   ├── server.js
│   ├── package.json
│   ├── Dockerfile
│   └── .dockerignore
│
├── docker-compose.yml
├── .gitignore
└── README.md
```

---

## Technologies Used

| Technology     | Purpose                    |
| -------------- | -------------------------- |
| Node.js        | Frontend Runtime           |
| Express.js     | Frontend Framework         |
| EJS            | Template Engine            |
| Flask          | Backend Framework          |
| Docker         | Containerization           |
| Docker Compose | Multi-Container Management |
| Git & GitHub   | Version Control            |

---

## Application Workflow

```text
User
  │
  ▼
Node.js Frontend (Port 3000)
  │
  ▼
Flask Backend (Port 5000)
  │
  ▼
JSON Response
  │
  ▼
Frontend Displays Result
```

---

## Backend API

### Endpoint

```http
POST /submit
```

### Request Body

```json
{
  "name": "John",
  "email": "john@example.com",
  "message": "Hello World"
}
```

### Response

```json
{
  "status": "success",
  "name": "John",
  "email": "john@example.com",
  "message": "Hello World"
}
```

---

## Docker Configuration

### Build and Run

```bash
docker compose up --build
```

### Stop Containers

```bash
docker compose down
```

### View Running Containers

```bash
docker ps
```

---

## Access Application

### Frontend

```text
http://localhost:3000
```

### Backend

```text
http://localhost:5000
```

---

## Docker Hub Images

### Frontend Image

```bash
docker push aniket350/node-frontend:v1
```

### Backend Image

```bash
docker push aniket350/flask-backend:v1
```

---

## GitHub Repository

```bash
git init
git add .
git commit -m "Initial Commit"
git branch -M main
git remote add origin <repository-url>
git push -u origin main
```

---

## .gitignore

Ignored files and folders:

```text
node_modules/
__pycache__/
.vscode/
.env
*.log
```

---

## Learning Outcomes

* Building a full-stack application
* Creating REST API using Flask
* Using Express.js as frontend server
* Containerizing applications with Docker
* Managing multiple containers using Docker Compose
* Publishing Docker images to Docker Hub
* Managing source code with Git and GitHub

---

## Author

Aniket Taksande

CDAC Assignment – Full Stack Docker Application
