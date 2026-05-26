# 🚀 DevSecOps Dashboard

A professional DevSecOps learning dashboard built using HTML, CSS, Docker, and AWS ECR.

---

## 👨‍💻 Developed By

**Krishna Yada**  
Senior Software Engineer | DevSecOps Learner 🚀  

---

## 📸 Project Overview

This project is a **multi-page DevSecOps dashboard** designed to:

- Learn real-world Linux, Docker, Kubernetes commands
- Understand Terraform & Networking tools
- Practice Docker image creation and AWS ECR deployment

---

## 🛠️ Tech Stack

- HTML5 + CSS3
- Docker (Nginx)
- AWS ECR (Elastic Container Registry)
- GitHub (Version Control)

---

## 📦 Clone Repository (SSH Method)

```bash
git clone git@github.com:<your-username>/devsecops-dashboard.git
cd devsecops-dashboard
```

---

## 🐳 Build Docker Image

```bash
docker build -t devsecops-ui .
```

---

## ▶️ Run Docker Container (Port 80)

```bash
docker run -d -p 80:80 --name devsecops-container devsecops-ui
```

👉 Access in browser:

```
http://<your-ec2-public-ip>
```

---

## ⚠️ If Port 80 is Busy

```bash
docker run -d -p 8080:80 devsecops-ui
```

Access:

```
http://<your-ec2-ip>:8080
```

---

## 🧹 Clean Old Container

```bash
docker rm -f devsecops-container
```

---

# ☁️ AWS ECR (Docker Image Push Process)

### ✅ 1. Login to AWS ECR

```bash
aws ecr get-login-password --region ap-south-1 \
| docker login --username AWS --password-stdin <account-id>.dkr.ecr.ap-south-1.amazonaws.com
```

---

### ✅ 2. Tag Docker Image

```bash
docker tag devsecops-ui:latest <account-id>.dkr.ecr.ap-south-1.amazonaws.com/krishna/demoecr:latest
```

---

### ✅ 3. Push Image to ECR

```bash
docker push <account-id>.dkr.ecr.ap-south-1.amazonaws.com/krishna/demoecr:latest
```

---

### ✅ 4. Pull & Run from ECR

```bash
docker pull <account-id>.dkr.ecr.ap-south-1.amazonaws.com/krishna/demoecr:latest
docker run -d -p 80:80 <account-id>.dkr.ecr.ap-south-1.amazonaws.com/krishna/demoecr:latest
```

---

## 🚀 Features

- ✅ Multi-page DevSecOps dashboard
- ✅ Linux, Docker, Kubernetes commands
- ✅ Terraform & Networking commands
- ✅ Clean premium UI design
- ✅ Dockerized application
- ✅ AWS ECR integration

---

## 📌 Project Highlights

- 🚀 Built end-to-end DevOps workflow
- ☁️ Integrated with AWS ECR
- 📦 Containerized using Docker
- 🌐 Deployed on EC2 instance
- 🔐 Used SSH-based GitHub workflow

---

## ⭐ Future Enhancements

- Add CI/CD using GitHub Actions
- Deploy using AWS ECS
- Add search & filtering in UI
- Add backend APIs

---

## 📢 Note

This project demonstrates **real-world DevOps practices**, including:
- Docker image creation
- AWS ECR integration
- GitHub version control (SSH)
- Deployment on EC2

---

✨ **Developed and Maintained by Krishna Yada** 🚀
``
