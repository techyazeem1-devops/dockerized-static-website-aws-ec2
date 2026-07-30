# Dockerized Static Website Deployment on AWS

## Project Overview

This project demonstrates how to containerize a static website using Docker and deploy it on an AWS EC2 Ubuntu server.

The website is packaged into a Docker image and deployed as a running Docker container using Nginx web server.

## Technologies Used

- HTML
- CSS
- JavaScript
- Docker
- Git & GitHub
- AWS EC2
- Linux
- Nginx

## Project Architecture

```
Developer Code
      ↓
GitHub Repository
      ↓
Dockerfile
      ↓
Docker Image Build
      ↓
Docker Container
      ↓
Nginx Web Server
      ↓
Live Website
```

## Docker Implementation

### Build Docker Image

```bash
sudo docker build -t static-website .
```

### Run Docker Container

```bash
sudo docker run -d -p 80:80 --name docker-static-website static-website
```

### Check Running Containers

```bash
sudo docker ps
```

### View Container Logs

```bash
sudo docker logs docker-static-website
```

## AWS EC2 Deployment

The application is deployed on an AWS EC2 Ubuntu instance using Docker.

### Deployment Steps

### 1. Launch EC2 Instance

- Created an Ubuntu EC2 instance on AWS
- Configured Security Group:
  - SSH (Port 22)
  - HTTP (Port 80)

### 2. Connect to EC2 Server

```bash
ssh -i key.pem ubuntu@public-ip
```

### 3. Update Ubuntu Packages

```bash
sudo apt update
```

### 4. Install Docker

```bash
sudo apt install docker.io -y
```

### 5. Clone GitHub Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate into project directory:

```bash
cd docker-static-website
```

### 6. Build Docker Image

```bash
sudo docker build -t static-website .
```

### 7. Run Docker Container

```bash
sudo docker run -d \
--name docker-static-website \
--restart always \
-p 80:80 \
static-website
```

### 8. Verify Container Status

```bash
sudo docker ps
```

### 9. Access Website

Open browser:

```
http://EC2-Public-IP
```

## Docker Container Management

### List Docker Images

```bash
sudo docker images
```

### Stop Container

```bash
sudo docker stop docker-static-website
```

### Remove Container

```bash
sudo docker rm docker-static-website
```

### Remove Unused Images

```bash
sudo docker image prune
```

## Learning Outcomes

- Learned Docker image and container concepts
- Created and managed Dockerfiles
- Containerized a static website application
- Used Git and GitHub for version control
- Deployed an application on AWS EC2
- Managed Linux-based cloud infrastructure
- Configured Docker container networking and port mapping

## Live Deployment

The static website is successfully deployed on AWS EC2 using Docker containerization.

## Future Improvements

- Configure custom domain name
- Enable HTTPS using SSL certificate
- Implement CI/CD pipeline using Jenkins
- Add automated Docker image deployment
## Live Demo Screenshot

![Live Website](screenshots/website-live.png)

## Author

Azeem Khan