# Jenkins Docker Swarm CI/CD Banking Application

## 🚀 Project Overview
This project demonstrates a complete CI/CD pipeline using **Jenkins**, **Docker**, **Docker Swarm**, and **Docker Stack** to deploy a multi-service banking application.

## 🧰 Tech Stack
- Jenkins (CI/CD)
- Docker
- Docker Swarm
- Docker Stack
- Apache Web Server
- AWS EC2
- GitHub
- Portainer

## 🏗 Architecture
- Jenkins builds Docker images
- Images pushed to Docker Hub
- Docker Swarm deploys services with replicas
- Load balancing handled by Swarm
- Portainer used for container monitoring

## 🔄 CI/CD Pipeline Stages
1. Git Checkout
2. Docker Image Build
3. Image Tagging
4. Push to DockerHub
5. Deploy using Docker Stack

## 📦 Services
| Service | Port |
|------|------|
| Internet Banking | 81 |
| Mobile Banking | 82 |
| Insurance | 83 |
| Loan | 84 |

## ⚙️ Swarm Commands
```bash
docker swarm init
docker stack deploy -c docker-compose.yml bank
docker stack ps bank
docker stack services bank
docker stack rm bank

