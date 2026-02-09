
# Microservices Social Media Platform

## Project Overview
This project demonstrates a microservices-based social media platform built using
Spring Boot, Spring Cloud, React, Docker, and RabbitMQ.

The platform includes:
- API Gateway
- Service Discovery (Eureka)
- User Service
- Post Service
- Notification Service
- Chat Service
- Media Service
- Analytics Service
- React Frontend

## Architecture
Microservices communicate via REST APIs and RabbitMQ events.
Service discovery is handled by Eureka Server.
Routing is handled using Spring Cloud Gateway.

## Setup Instructions

### Prerequisites
- Java 17+
- Node.js 18+
- Docker & Docker Compose
- Maven

### Run using Docker
```bash
docker-compose up --build
```

Frontend: http://localhost:3000  
Eureka Dashboard: http://localhost:8761  
API Gateway: http://localhost:8080  

## Features
- Microservices architecture
- Event-driven communication
- Real-time notifications
- WebSocket chat
- Docker containerization
- Distributed tracing ready
- Centralized logging ready

## Deployment
The application can be deployed to AWS, Azure, or GCP using Docker containers
or Kubernetes manifests located in `/kubernetes`.
