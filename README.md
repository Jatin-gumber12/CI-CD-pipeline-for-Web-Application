# DevOps CI/CD Project 🚀

This is a sample project demonstrating a **DevOps CI/CD pipeline** using:
- Node.js (Express App)
- Docker
- Jenkins
- Kubernetes

## 📂 Project Structure
```
DevOps-CI-CD-Project/
│── app/                 # Node.js app
│   ├── server.js
│   ├── package.json
│── Dockerfile           # Docker container setup
│── Jenkinsfile          # Jenkins CI/CD pipeline
│── k8s/                 # Kubernetes manifests
│   ├── deployment.yaml
│   ├── service.yaml
│── .gitignore
│── README.md
```

## 🛠 Setup Instructions

### 1. Run Locally
```bash
cd app
npm install
node server.js
```
Visit: [http://localhost:3000](http://localhost:3000)

### 2. Run with Docker
```bash
docker build -t devops-ci-cd-app .
docker run -p 3000:3000 devops-ci-cd-app
```

### 3. Kubernetes Deployment
```bash
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl get svc
```

Then visit the **NodePort/LoadBalancer URL**.

## 📌 Notes
- Update `your-dockerhub-username` in `Jenkinsfile` and Kubernetes manifests.
- Requires Jenkins with Docker + Kubernetes plugins installed.
