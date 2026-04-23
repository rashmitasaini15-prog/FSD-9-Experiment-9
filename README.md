# Student Details
Name: Rashmita Saini
UID: 24BCC70013
Course: B.E. CSE (Cloud Computing)
Subject: Full Stack Development
University: Chandigarh University

## Experiment 9.1: Dockerizing React Application with Multi-Stage Build
# Aim
To containerize a React application using Docker multi-stage builds for optimized production deployment.

# Objectives
Configure Dockerfile with multi-stage build
Optimize image size using lightweight base images
Serve React app using Nginx
Enable gzip compression and caching
Understand container-based deployment

# Technologies Used
React.js
Docker
Nginx
Node.js
JavaScript (ES6)

# Description
This experiment demonstrates how to containerize a React application using Docker. A multi-stage build approach is used where the first stage builds the React application using Node.js, and the second stage serves the optimized static files using Nginx.
This approach significantly reduces the final image size and improves performance. Nginx is configured to enable gzip compression and caching, making the application production-ready.
# Features
Multi-stage Docker build
Optimized lightweight image (<100MB)
Nginx-based static file serving
Gzip compression enabled
Static asset caching
Production-ready deployment
 
# Learning Outcomes
After completing this experiment, I learned:
How to create Docker images for React apps
How multi-stage builds optimize performance
How to configure Nginx for production
How containerization improves deployment
How to reduce image size efficiently


## Experiment 9.2: CI/CD Pipeline with GitHub Actions
# Aim
To implement an automated CI/CD pipeline for a React application using GitHub Actions.

# Objectives
Configure GitHub Actions workflow
Automate build and testing process
Build and push Docker images
Use GitHub Container Registry
Implement deployment notifications
# Technologies Used
React.js
GitHub Actions
Docker
GitHub Container Registry (GHCR)
JavaScript (ES6)
# Description
This experiment focuses on automating the software development lifecycle using GitHub Actions. A workflow is created that triggers on code push or pull request.
The pipeline installs dependencies, runs tests, builds the application, creates a Docker image, and pushes it to GitHub Container Registry. Notifications are sent upon successful deployment, ensuring better monitoring and automation.

# Features
Automated build and test process
Docker image creation and push
Version tagging using commit SHA
CI/CD pipeline automation
Integration with GitHub repository
Deployment notifications
# Learning Outcomes
After completing this experiment, I learned:
How CI/CD pipelines work
How to automate testing and deployment
How to use GitHub Actions workflows
How to build and push Docker images
How to manage versioning with commit IDs


## Experiment 9.3: AWS Deployment with Load Balancing & Auto-Scaling
# Aim
To deploy a containerized application on AWS with load balancing and auto-scaling for high availability.

# Objectives
Configure AWS infrastructure using Terraform
Deploy containers using ECS (Fargate)
Set up Application Load Balancer (ALB)
Implement auto-scaling policies
Integrate CI/CD pipeline for deployment
# Technologies Used
AWS (ECS, ALB, VPC)
Terraform
Docker
GitHub Actions
Node.js
# Description
This experiment demonstrates production-level deployment of a containerized application on AWS. Infrastructure is provisioned using Terraform, including VPC, subnets, load balancer, and ECS cluster.
The application is deployed using ECS Fargate, eliminating the need to manage servers. An Application Load Balancer distributes traffic across multiple instances, while auto-scaling ensures that the system adjusts based on load, providing high availability and reliability.

# Features
Deployment across multiple availability zones
Application Load Balancer integration
Auto-scaling (2–4 instances)
Infrastructure as Code using Terraform
Zero-downtime deployments
Scalable and fault-tolerant architecture

# Learning Outcomes
After completing this experiment, I learned:
How to deploy applications on AWS ECS
How load balancing improves performance
How auto-scaling ensures reliability
How to use Terraform for infrastructure
How to build production-ready systems
