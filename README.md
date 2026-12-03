# ==================================================
# JENKINS INSTALLATION
# ==================================================

sudo dnf update -y

sudo dnf install java-21-amazon-corretto -y

java -version

sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/rpm-stable/jenkins.repo

sudo rpm --import https://pkg.jenkins.io/rpm-stable/jenkins.io-2026.key

sudo dnf install jenkins -y

sudo dnf install git -y

# Configure Jenkins port 8081

sudo mkdir -p /etc/systemd/system/jenkins.service.d

printf '[Service]\nEnvironment="JENKINS_PORT=8081"\n' | sudo tee /etc/systemd/system/jenkins.service.d/override.conf

sudo systemctl daemon-reload

sudo systemctl enable jenkins

sudo systemctl start jenkins

sudo systemctl status jenkins

# Press q to exit status

sudo ss -lntp | grep 8081

sudo cat /var/lib/jenkins/secrets/initialAdminPassword

# Open http://EC2-PUBLIC-IP:8081
# Install suggested plugins
# Create administrator account


# ==================================================
# Q1: JENKINS PIPELINE - BUILD AND TEST (5 MARKS)
# ==================================================

# Create GitHub repository: GLA-tech solutation

# Create index.html and Jenkinsfile in GitHub

# Jenkins Dashboard > New Item > Pipeline
# Enter name: GLA-tech solutation
# Definition: Pipeline script from SCM
# SCM: Git
# Repository URL: Your GitHub repository URL
# Branch Specifier: */main
# Script Path: Jenkinsfile
# Apply > Save > Build Now

# Verify Checkout, Build, Test and SUCCESS

# Take screenshots


# ==================================================
# Q2: DOCKERFILE AND IMAGE BUILDING (5 MARKS)
# ==================================================

sudo dnf install docker -y

sudo systemctl start docker

sudo systemctl enable docker

docker --version

sudo usermod -aG docker ec2-user

newgrp docker

docker ps

mkdir -p ~/GLA-Saksham-Portal

cd ~/GLA-Saksham-Portal

nano index.html

# Paste index.html content
# Ctrl+O > Enter > Ctrl+X

nano Dockerfile

# Paste Dockerfile content
# Ctrl+O > Enter > Ctrl+X

ls

cat Dockerfile

docker build -t gla-saksham-portal .

docker images


# ==================================================
# Q3: DOCKER CONTAINER MANAGEMENT (10 MARKS)
# ==================================================

docker run -d --name gla-portal-container -p 8080:80 gla-tech-solutation

docker ps

curl http://localhost:8080

# Open http://EC2-PUBLIC-IP:8080
# Take browser screenshot before stopping container

docker ps

docker stop gla-portal-container

docker ps -a

docker rm gla-portal-container

docker ps -a

docker images

# Do not delete the Docker image


# ==================================================
# Q4: DOCKER NETWORKING (5 MARKS)
# ==================================================

docker network create gla-network

docker network ls

docker run -dit --name gla-web --network gla-network nginx

docker run -dit --name gla-client --network gla-network busybox sh

docker ps

docker network inspect gla-network

docker exec gla-client ping -c 4 gla-web

docker exec gla-client wget -qO- http://gla-web

# Take screenshots of successful communication


# ==================================================
# Q5: KUBERNETES DEPLOYMENT (10 MARKS)
# ==================================================

# Check EC2 resources

free -h

nproc

df -h

docker --version

docker ps

docker images

# Do not stop Jenkins or previous Docker containers

# Install Minikube using RPM

cd ~

curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-latest.x86_64.rpm

sudo rpm -Uvh minikube-latest.x86_64.rpm

minikube version

# Configure Minikube Docker driver

minikube config set driver docker

# Start Minikube

minikube start --driver=docker --cpus=2 --memory=3072 --disk-size=20g

minikube status

minikube kubectl -- get nodes

# Configure kubectl alias

echo 'alias kubectl="minikube kubectl --"' >> ~/.bashrc

source ~/.bashrc

kubectl get nodes

kubectl cluster-info

# Load previously created Docker image

docker images

minikube image load gla-saksham-portal:latest

minikube image ls

# Create Kubernetes deployment

cd ~/GLA-tech soluatation

nano deployment.yaml

# Paste deployment.yaml content
# Ctrl+O > Enter > Ctrl+X

cat deployment.yaml

kubectl apply -f deployment.yaml

kubectl rollout status deployment/gla-portal-deployment

kubectl get deployments

kubectl get pods

kubectl get replicasets

kubectl describe deployment gla-portal-deployment

# Automatically describe the first application pod

kubectl describe pod $(kubectl get pods -l app=gla-portal-deployment -o jsonpath='{.items[0].metadata.name}')

# Verify that both pods are Running
# Verify deployment shows 2/2 READY
# Take screenshots


# ==================================================
# Q6: KUBERNETES SERVICE AND ACCESS (5 MARKS)
# ==================================================

nano service.yaml

# Paste service.yaml content
# Ctrl+O > Enter > Ctrl+X

cat service.yaml

kubectl apply -f service.yaml

kubectl get services

kubectl describe service gla-portal-service

kubectl get endpoints gla-portal-service

# Get Minikube service URL

minikube service gla-portal-service --url

# Automatically test assigned NodePort

curl $(minikube service gla-portal-service --url)

# Port forwarding on port 8082

kubectl port-forward --address 0.0.0.0 service/gla-portal-service 8082:80

# KEEP TERMINAL RUNNING
# DO NOT PRESS CTRL+C

# Open http://EC2-PUBLIC-IP:8082

# Take final browser screenshot


# ==================================================
# COMPLETE ASSIGNMENT - 40 MARKS
# ==================================================
