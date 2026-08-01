# AWS ECS CI/CD Pipeline

Production-ready CI/CD pipeline for deploying a Dockerized website to Amazon ECS using AWS Developer Tools.

## Architecture

GitHub
↓
AWS CodePipeline
↓
AWS CodeBuild
↓
Amazon ECR
↓
Amazon ECS (Fargate)
↓
Application Load Balancer

## AWS Services Used

- Amazon ECS (Fargate)
- Amazon ECR
- AWS CodePipeline
- AWS CodeBuild
- AWS CodeConnections
- Application Load Balancer
- IAM
- CloudWatch

## Features

- Automated CI/CD pipeline
- Docker image build
- Push image to Amazon ECR
- Automatic ECS deployment
- GitHub integration
- Zero manual deployment

## Project Structure

```
website/
├── Dockerfile
├── buildspec.yml
├── index.html
├── styles.css
├── images/
└── README.md
```

## Deployment Flow

1. Push code to GitHub
2. CodePipeline detects changes
3. CodeBuild builds Docker image
4. Image pushed to Amazon ECR
5. ECS deploys latest image automatically
6. Application becomes available through ALB

## Technologies

- Docker
- AWS ECS
- Amazon ECR
- AWS CodeBuild
- AWS CodePipeline
- GitHub
- Nginx
