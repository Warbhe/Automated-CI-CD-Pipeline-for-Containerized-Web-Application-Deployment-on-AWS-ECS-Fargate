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

&bull; Created a GitHub repository for the website. \
&bull; Maintained application files and Dockerfile. \
&bull; Connected GitHub with AWS CodePipeline.

**2. Docker Containerization**

&bull; Installed Docker on an Amazon Linux EC2 instance. \
&bull; Created a Dockerfile using the Nginx base image. \
&bull; Built a Docker image for the website.\
&bull; Tested the application locally using Docker.

**3. Amazon ECR Configuration**

&bull; Created a private ECR repository named website. \
&bull; Configured IAM permissions for ECR access. \ 
&bull; Authenticated Docker with Amazon ECR. \
&bull; Pushed the Docker image into the ECR repository.

**4. Amazon ECS Configuration**

&bull; Created an ECS cluster using AWS Fargate. \
&bull; Created an ECS task definition. \
&bull; Configured container image, CPU, memory, and port mappings. \
&bull; Created an ECS service. \
&bull; Configured desired task count and networking.

**5. Application Load Balancer**

&bull; Created an Application Load Balancer. \
&bull; Configured a target group. \
&bull; Configured health checks. \ 
&bull; Connected the ECS service to the existing load balancer.

**6. CI/CD Pipeline Configuration**

&bull; Created an AWS CodeBuild project. \
&bull; Connected the GitHub repository. \ 
&bull; Configured the buildspec.yml file. \ 
&bull; Created an AWS CodePipeline pipeline. \
&bull; Configured GitHub as the source provider. \
&bull;Configured CodeBuild as the build provider. \
&bull; Configured Amazon ECS as the deployment provider.

**CI/CD Workflow**

- Developer pushes new code to GitHub. \
- GitHub triggers AWS CodePipeline. \
- CodePipeline retrieves the latest source code. \
- AWS CodeBuild executes the buildspec.yml file. \
- Docker image is built automatically. \
- The image is pushed to Amazon ECR. \
- An imagedefinitions.json artifact is generated. \
- CodePipeline deploys the updated image to Amazon ECS. \
- ECS starts updated application tasks. \
- Users access the updated website through the Application Load Balancer DNS endpoint.


# Cleanup and Cost Management

To avoid unnecessary AWS charges after completing the project:

1.Delete the ECS service.

2.Stop all running ECS tasks.

3.Delete the ECS cluster.

4.Deregister unused ECS task definitions.

5.Delete the Application Load Balancer.

6.Delete the target group.

7.Delete unused ECR images and repositories.

8.Delete the CodePipeline pipeline.

9.Delete the CodeBuild project.

10.Delete unused IAM roles and resources.

11.Terminate EC2 instances if no longer required.

**Key Skills** : AWS | DevOps | Docker | GitHub | CI/CD | CodePipeline | CodeBuild | Amazon ECR | Amazon ECS | Fargate | IAM | Linux | Nginx
