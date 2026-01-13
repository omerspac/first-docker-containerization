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
docker build -t fastapi-docker .
docker run -p 8000:8000 --name fastapi-app fastapi-docker 
```

### Access the API At:
```bash
http://localhost:8000
```

## ⚙️ Run NextJS Container
```bash
docker build -t nextjs-docker .
docker run -p 3000:3000 --name nextjs-app nextjs-docker
```

### Access the App At:
```bash
http://localhost:3000
```

---

## Image
![alt text](image.png)

## Container
![alt text](image-1.png)