pipeline {
    agent any
    stages {
        stage('Clone Repository') {
            steps {
                git 'https://github.com/your-username/DevOps-CI-CD-Project.git'
            }
        }
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t devops-ci-cd-app .'
            }
        }
        stage('Run Tests') {
            steps {
                sh 'echo "No tests yet"'
            }
        }
        stage('Push to DockerHub') {
            steps {
                withCredentials([string(credentialsId: 'dockerhub-password', variable: 'DOCKERHUB_PASS')]) {
                    sh 'echo $DOCKERHUB_PASS | docker login -u your-dockerhub-username --password-stdin'
                    sh 'docker tag devops-ci-cd-app your-dockerhub-username/devops-ci-cd-app:latest'
                    sh 'docker push your-dockerhub-username/devops-ci-cd-app:latest'
                }
            }
        }
        stage('Deploy to Kubernetes') {
            steps {
                sh 'kubectl apply -f k8s/deployment.yaml'
                sh 'kubectl apply -f k8s/service.yaml'
            }
        }
    }
}
