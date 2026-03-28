````
# 🚀 Assignment 2 - Dockerized Backend API

## 📌 Objective
This project demonstrates:
- Building a simple backend API
- Containerizing the application using Docker
- Running and verifying the application inside a container

---

## 🛠️ Tech Stack
- Python
- FastAPI
- Docker

---

## 📂 Project Structure
assignment-2/
│
├── main.py
├── requirements.txt
├── Dockerfile

---

## ⚙️ API Endpoints

### 🔹 Root Endpoint
- **URL:** `/`
- **Method:** GET  
- **Response:**
```json
{
  "message": "Hello World"
}
````

### 🔹 Data Endpoint

* **URL:** `/data`
* **Method:** GET
* **Response:**

```json
{
  "name": "Akash",
  "role": "Developer",
  "status": "Learning Docker"
}
```

---

## ▶️ Running Without Docker

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Run server

```bash
uvicorn main:app --reload
```

### 3. Open in browser

* [http://127.0.0.1:8000](http://127.0.0.1:8000)
* [http://127.0.0.1:8000/data](http://127.0.0.1:8000/data)

---

## 🐳 Running With Docker

### 1. Build Docker Image

```bash
docker build -t my-fastapi-app .
```

### 2. Run Docker Container

```bash
docker run -d -p 8000:8000 my-fastapi-app
```

### 3. Verify Application

* [http://localhost:8000](http://localhost:8000)
* [http://localhost:8000/data](http://localhost:8000/data)

---

