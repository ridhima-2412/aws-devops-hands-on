# 04 - Container Services

**Services used:** Amazon ECR, Amazon ECS, AWS Fargate, Amazon EC2, AWS Systems Manager
**Tools:** Docker

## Problem
A premier medical research center has decided to launch key applications bundled in Docker containers to improve portability and deployment efficiency. The center wants a solution to store, manage, and share their Docker images securely across research teams. They desire a fast, efficient container orchestration environment that can handle their services without the overhead of managing underlying infrastructure.

## Solution
Stored the Docker image in Amazon ECR and ran it with Amazon ECS on AWS Fargate.

## Architecture
EC2 (build image) → ECR (store image) → ECS task on Fargate (run container) → Browser on port 8443

## Steps
1. Connected to an EC2 instance using Systems Manager (no SSH).
2. Installed Docker and its dependencies.
3. Reviewed the Dockerfile and set environment variables.
4. Created an ECR repository.
5. Built the Docker image and pushed it to ECR.
6. Copied the image URI.
7. Added an inbound security group rule for port 8443.
8. Created an ECS task definition for Fargate using the image URI.
9. Ran the task.
10. Copied the task's public IP and opened the app in the browser.
11. DIY: deployed a second application using ECR.

## Result

### First application
<img width="1917" height="723" alt="Screenshot 2027-01-01 223319" src="https://github.com/user-attachments/assets/87b60312-a1a8-4d95-b6fe-cdf1e3c2d94d" />


### Second application (DIY)
<img width="1907" height="711" alt="Screenshot 2027-01-01 225139" src="https://github.com/user-attachments/assets/2a88c785-3865-4bc1-8b5b-648ed75d46b4" />


## What I learned
- A Dockerfile defines how an image is built.
- ECR is a private registry for storing and sharing images.
- A task definition tells ECS which image to run and with what resources and ports.
- With Fargate, I don't have to manage the servers running the containers.

## Possible improvement
Run it as an ECS service behind a load balancer with HTTPS, so failed tasks are replaced and the address stays the same.
