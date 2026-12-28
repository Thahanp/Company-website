
# Company Landing Page

## 1. Project Overview

Company Landing Page is a professional and responsive company website developed using HTML5 and CSS3.

The website is served using Nginx inside a Docker container.

A Jenkins Declarative Pipeline automates the CI/CD process, including:

- Fetching source code from GitHub.
- Building a Docker image.
- Pushing the image to Docker Hub.
- Pulling the image on a separate deployment server.
- Deploying the application using Docker.
- Verifying the application.

## 2. Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Website styling |
| Nginx | Web server |
| Docker | Containerization |
| GitHub | Source code management |
| Docker Hub | Docker image registry |
| Jenkins | CI/CD automation |
| Linux | Build and deployment servers |

## 3. Project Structure

company-website/

├── index.html
├── style.css
├── Dockerfile
├── Jenkinsfile
└── README.md

### File Description

**index.html**
Contains the complete website structure and content.

**style.css**
Contains website styling, animations and responsive design.

**Dockerfile**
Defines how the website is packaged into an Nginx Docker image.

**Jenkinsfile**
Defines the automated CI/CD pipeline.

**README.md**
Contains project documentation and deployment instructions.

## 4. Run the Application Locally

### Step 1: Clone the Repository

git clone https://github.com/username/company-website.git

### Step 2: Enter the Project Directory

cd company-website

### Step 3: Build Docker Image

docker build -t company-website .

### Step 4: Run Docker Container

docker run -d \
  --name company-website \
  -p 9090:80 \
  company-website

### Step 5: Access the Website

Open your browser:

http://localhost:9090

The website will be served through Nginx.

## 5. How Docker Is Used

Docker packages the static website and Nginx web server into a single container image.

### Docker Workflow

1. Docker reads the Dockerfile.
2. Downloads the official Nginx Alpine image.
3. Copies index.html and style.css into the Nginx web directory.
4. Creates the Docker image.
5. Runs the container.
6. Nginx serves the website on port 80 inside the container.

### Port Mapping

9090:80

- 9090 = Host machine port.
- 80 = Container port.

Users access the website through port 9090.

## 6. Jenkins CI/CD Pipeline

The project uses Jenkins Declarative Pipeline for automated deployment.

### Pipeline Stages

**Stage 1: Checkout**

Jenkins fetches the application source code from GitHub on the build server.

**Stage 2: Build Docker Image**

The build server creates a Docker image using the Dockerfile.

**Stage 3: Push to Docker Hub**

Jenkins authenticates using stored credentials and pushes the Docker image to Docker Hub.

**Stage 4: Deploy Application**

The deployment server:

1. Authenticates with Docker Hub.
2. Pulls the newly built Docker image.
3. Stops and removes the previous application container.
4. Creates a new application container.
5. Maps host port 9090 to container port 80.

**Stage 5: Verify Deployment**

Jenkins checks:

- Whether the Docker container is running.
- Whether the website responds successfully over HTTP.

### Deployment Architecture

Developer
    |
    v
GitHub Repository
    |
    v
Jenkins Controller
    |
    v
Build Server
    |
    | Docker Build
    | Docker Push
    v
Docker Hub
    |
    | Docker Pull
    v
Deployment Server
    |
    | Docker Run
    v
Nginx Container
    |
    v
Website - Port 9090

## 7. Jenkins Configuration

### Required Jenkins Agents

Configure two separate Jenkins agents.

Build Server:
- Label: build-server
- Docker installed.
- Git available.
- Permission to execute Docker commands.

Deployment Server:
- Label: deployment-server
- Docker installed.
- curl installed.
- Permission to execute Docker commands.

Both agents must be connected to Jenkins.

The Jenkins controller does not perform Docker builds or deployments.

### Required Jenkins Credentials

Create a Jenkins username/password credential for Docker Hub.

Credential ID:

dockerhub-credentials

Use a Docker Hub access token as the password.

### Jenkinsfile Placeholders

Replace the following values:

DOCKERHUB_USERNAME
Your Docker Hub username.

DOCKERHUB_REPOSITORY
Your Docker Hub repository name.

DOCKERHUB_CREDENTIAL_ID
Your Jenkins Docker Hub credential ID.

GITHUB_REPOSITORY_URL
Your GitHub repository clone URL.

Also ensure that your GitHub repository uses the main branch or update the branch name in the Jenkinsfile.

## 8. Deployment Access

After a successful Jenkins pipeline execution, access the application using:

http://DEPLOYMENT_SERVER_IP:9090

Replace DEPLOYMENT_SERVER_IP with the actual deployment server IP address.

Ensure that the server firewall or cloud security group allows inbound TCP traffic on port 9090.

## 9. Important Notes

- Never hardcode Docker Hub passwords or access tokens.
- Store credentials securely in Jenkins.
- Docker images are built only on the build server.
- The application is deployed only on the deployment server.
- Jenkins agents communicate with the Jenkins controller without requiring SSH deployment.
- The deployment server must be able to access Docker Hub.
- The GitHub repository must contain all five project files.

## 10. Expected Result

After a successful pipeline execution:

- The Docker image is available in Docker Hub.
- The deployment server runs the new application container.
- Nginx serves the website.
- The application is accessible on port 9090.

## 11. Conclusion

This project demonstrates a basic end-to-end DevOps workflow using HTML, CSS, Docker, Nginx, GitHub, Docker Hub and Jenkins.

It demonstrates source code management, containerization, automated image building, image publishing, deployment and verification using separate build and deployment servers.
