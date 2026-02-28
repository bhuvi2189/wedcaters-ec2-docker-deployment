# 🍽️ WedCaters – Catering Service Web Application

## 📌 Project Overview
WedCaters is a full-stack web application designed for catering service management.  
Users can explore services, book events, and manage catering requirements easily.

---

## 🚀 Tech Stack
- Frontend: React.js
- Backend: Node.js / Express.js
- Database: (Mention if used – MongoDB etc.)
- Containerization: Docker
- Deployment: AWS EC2

---

## 🐳 Docker Implementation

This project is containerized using Docker.

### Step 1: Build Docker Image
docker build -t admantbhuvi/wedcaters:01 .

### Step 2: Run Container
docker run -d -p 3000:3000 admantbhuvi/wedcaters:01

The application runs inside a Docker container.

---

## ☁️ AWS Deployment

The Docker image was pushed to Docker Hub and deployed on an AWS EC2 instance.

### Deployment Steps:
1. Created Docker image locally
2. Pushed image to Docker Hub
3. Launched AWS EC2 instance
4. Pulled image from Docker Hub
5. Ran container using Docker

AWS Service Used:
- Amazon EC2

---

## 🌍 Live Application
http://<your-ec2-public-ip>:3000

---

## 📂 Features
- User-friendly UI
- Event booking system
- Responsive design
- Cloud deployment using Docker & AWS

---

## 👨‍💻 Author
Bhuvanesh  
Cloud & DevOps Enthusiast 🚀