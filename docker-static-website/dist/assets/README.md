 # Dockerized Static Website Deployment on AWS

## Project Overview
This project demonstrates how to containerize a static website using Docker and deploy it using container technology.

## Technologies Used
- HTML
- CSS
- JavaScript
- Docker
- Git & GitHub
- AWS EC2
- Linux

## Project Flow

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
Website Deployment

## Docker Commands Used

Build Docker Image:

docker build -t static-website .

Run Container:

docker run -d -p 8080:80 static-website

Check Running Containers:

docker ps

## Learning Outcomes
- Learned Docker image and container concepts
- Created Dockerfile for static website
- Managed project using Git and GitHub
- Prepared application for cloud deployment