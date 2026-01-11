# 🚀 Dockerized Full Stack Application (Express + Flask)

## 📌 Project Overview

This project demonstrates a **full-stack web application** using:

* **Frontend:** Node.js with Express
* **Backend:** Python Flask
* **Containerization:** Docker
* **Orchestration:** Docker Compose

The Express frontend provides a user form, sends the data to the Flask backend, and displays the backend response. Both services run in **separate Docker containers** connected through a **common Docker network**.

---

## 🗂️ Project Folder Structure

```
Docker-Project/
│
├── frontend/
│   ├── app.js
│   ├── package.json
│   ├── package-lock.json
│   └── Dockerfile
│
├── backend/
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
│
├── docker-compose.yml
├── .gitignore
└── README.md
```

---

## 🖥️ Frontend (Node.js + Express)

### Description

* Built using **Express.js**
* Displays an HTML form for user input (Name & Email)
* Sends form data to the Flask backend using **Axios**

### Key Functionality

* Runs on **port 3000**
* Accepts user input via a form
* Sends data as **JSON** to backend endpoint `/submit`

---

## 🔙 Backend (Flask)

### Description

* Built using **Python Flask**
* Receives JSON data from the frontend
* Processes the data and returns a response

### Key Functionality

* Runs on **port 5000**
* Exposes a POST API endpoint `/submit`
* Reads incoming JSON data using `request.get_json()`

---

## 🔗 Frontend–Backend Connection

* Communication is done using **HTTP POST requests**
* The frontend sends data to the backend using the Docker Compose **service name** `backend`

```js
axios.post("http://backend:5000/submit", data)
```

* Docker Compose automatically creates a shared network
* Service names act as hostnames inside the network

---

## 🐳 Docker Configuration

### Frontend Dockerfile

* Uses `node:18` base image
* Installs dependencies
* Exposes port `3000`

### Backend Dockerfile

* Uses `python:3.9` base image
* Installs dependencies from `requirements.txt`
* Exposes port `5000`

---

## 🧩 Docker Compose

Docker Compose is used to:

* Run frontend and backend together
* Ensure both services are on the same network
* Manage inter-service communication

### Services

* **frontend** → [http://localhost:3000](http://localhost:3000)
* **backend** → internal access via `backend:5000`

---

## ▶️ How to Run the Project

### Prerequisites

* Docker
* Docker Compose

### Steps

```bash
docker-compose up --build
```

### Access the Application

* Open browser: **[http://localhost:3000](http://localhost:3000)**
* Fill the form and submit
* Backend response will be displayed

---

## 📦 Docker Hub

Both frontend and backend images can be pushed to Docker Hub using:

```bash
docker build -t sanchit019/node-frontend
docker build -t sanchit019/flask-backend

docker push sanchit019/node-frontend
docker push sanchit019/flask-backend
```

---

## 📁 Git Ignore

The following files/folders are ignored:

```
node_modules/
.vscode/
__pycache__/
.env
```

---

## ✅ Conclusion

This project successfully demonstrates:

* Frontend–backend communication
* Docker containerization
* Docker Compose networking
* Clean separation of services

The application follows best practices and fulfills all assignment requirements.

---

## 👤 Author

**Sanchit Kumar**
