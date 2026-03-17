# Dockerized Node.js Application Deployment using Kubernetes

## 🚀 Project Overview
This is a simple **Node.js application** deployed using **Docker** and **Kubernetes**.  
The project demonstrates containerization, image creation, pushing to DockerHub, and deploying on a Kubernetes cluster using **Minikube**.

---

## 🛠️ Technologies Used
- **Node.js** – Backend application
- **Docker** – Containerization
- **Kubernetes** – Deployment orchestration
- **Minikube** – Local Kubernetes cluster
- **kubectl** – Kubernetes command-line tool
- **Git & GitHub** – Version control

---

## 📂 Project Structure

devops-kubernetes-project/
│
├── app.js # Node.js application
├── package.json # Project dependencies
├── Dockerfile # Docker image build file
├── deployment.yaml # Kubernetes Deployment file
├── service.yaml # Kubernetes Service file
└── README.md # Project documentation

## ⚡ Steps to Run Project

### 1. Clone Repo
```bash
git clone https://github.com/<your-username>/devops-kubernetes-project.git
cd devops-kubernetes-project
2. Build Docker Image
docker build -t <your-dockerhub-username>/devops-node-app .
3. Push Docker Image to DockerHub
docker login
docker push <your-dockerhub-username>/devops-node-app
4. Start Kubernetes Cluster
minikube start
kubectl get nodes
5. Deploy Application on Kubernetes
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl get pods
6. Access Application
minikube service devops-service

Open the URL in your browser.
You should see:

Hello from Kubernetes DevOps Project!
📌 Key Features

Containerized Node.js application using Docker

Pushed Docker image to DockerHub

Deployed on Kubernetes with Minikube

Created Deployment & Service YAML files

Managed pods and services using kubectl

📌 Author

Krupali Ghediya

GitHub: https://github.com/ghediyakrupali06

LinkedIn: https://www.linkedin.com/in/krupali-ghediya
