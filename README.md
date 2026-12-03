# Automated-CI-CD-Pipeline-for-Containerized-Web-Application-Deployment-on-AWS-ECS-Fargate
This project demonstrates an end-to-end DevOps implementation using AWS services to automate the build, containerization, and deployment of a web application.

The application source code is maintained in GitHub. Whenever a developer pushes changes to the repository, AWS CodePipeline automatically triggers AWS CodeBuild to build a Docker image and push it to Amazon Elastic Container Registry (ECR). The updated image is then deployed to Amazon Elastic Container Service (ECS) using AWS Fargate.

An Application Load Balancer distributes incoming traffic to the running application containers.

The primary objective is to implement a fully automated CI/CD pipeline that reduces manual deployment efforts and enables continuous delivery.

# Architecture:

Workflow:

GitHub → AWS CodePipeline → AWS CodeBuild → Amazon ECR → Amazon ECS (Fargate) → Application Load Balancer → End Users


<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/465d36cd-8649-478d-a447-d29e34c6e628" />

# Project Architecture Details

**1. Source Code Management**

- Created a GitHub repository for the website.
- Maintained application files and Dockerfile.
- Connected GitHub with AWS CodePipeline.

**2. Docker Containerization**

- Installed Docker on an Amazon Linux EC2 instance.
- Created a Dockerfile using the Nginx base image.
- Built a Docker image for the website.
- Tested the application locally using Docker.

**3. Amazon ECR Configuration**

- Created a private ECR repository named website.
- Configured IAM permissions for ECR access.
- Authenticated Docker with Amazon ECR.
- Pushed the Docker image into the ECR repository.

**4. Amazon ECS Configuration**

- Created an ECS cluster using AWS Fargate.
- Created an ECS task definition.
- Configured container image, CPU, memory, and port mappings.
- Created an ECS service.
- Configured desired task count and networking.

**5. Application Load Balancer**

- Created an Application Load Balancer.
- Configured a target group.
- Configured health checks.
- Connected the ECS service to the existing load balancer.

**6. CI/CD Pipeline Configuration**

- Created an AWS CodeBuild project.
- Connected the GitHub repository.
- Configured the buildspec.yml file.
- Created an AWS CodePipeline pipeline.
- Configured GitHub as the source provider.
- Configured CodeBuild as the build provider.
- Configured Amazon ECS as the deployment provider.

**CI/CD Workflow**

1. Developer pushes new code to GitHub.
2. GitHub triggers AWS CodePipeline.
3. CodePipeline retrieves the latest source code.
4. AWS CodeBuild executes the buildspec.yml file.
5. Docker image is built automatically.
6. The image is pushed to Amazon ECR.
7. An imagedefinitions.json artifact is generated.
8. CodePipeline deploys the updated image to Amazon ECS.
9. ECS starts updated application tasks.
10. Users access the updated website through the Application Load Balancer DNS endpoint.


# Cleanup and Cost Management

To avoid unnecessary AWS charges after completing the project:

1. Delete the ECS service.
2. Stop all running ECS tasks.
3. Delete the ECS cluster.
4. Deregister unused ECS task definitions.
5. Delete the Application Load Balancer.
6. Delete the target group.
7. Delete unused ECR images and repositories.
8. Delete the CodePipeline pipeline.
9. Delete the CodeBuild project.
10. Delete unused IAM roles and resources.
11. Terminate EC2 instances if no longer required.

**Key Skills** : 
- AWS | DevOps | Docker | GitHub | CI/CD | CodePipeline | CodeBuild | Amazon ECR | Amazon ECS | Fargate | IAM | Linux | Nginx
