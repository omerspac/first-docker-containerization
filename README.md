# 🚀 First Time Exploring Docker

This repository documents my **first hands-on experience with Docker**.  
The goal was to understand how Docker works by **creating images** and **running containers** for both a backend and a frontend application.

---

## 📂 Project Structure

```bash
.
├── fastapi-docker/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── main.py
│
├── nextjs-docker/
│   ├── Dockerfile
│   ├── package.json
│   └── ...
```

---

## ⚙️ Run FastAPI Container
```bash
docker build -t fastapi-app ./fastapi-docker
docker run -d -p 8000:8000 fastapi-app
```

## Access the API At:
```bash
http://localhost:8000
```

## ⚙️ Run NextJS Container
```bash
docker build -t fastapi-app ./nextjs-docker
docker run -d -p 8000:8000 nextjs-app
```

## Access the App At:
```bash
http://localhost:3000
```