# Complete DevOps Project: GitHub Webhook → Jenkins → Docker → New AWS EC2

## Project objective

Build a complete automatic CI/CD pipeline.

A developer creates or changes application code in VS Code and pushes it to GitHub. GitHub sends a webhook to Jenkins. Jenkins checks out the latest code, builds a Docker image, pushes the image to Docker Hub, and connects to a **new AWS EC2 deployment server** to deploy the application.

**Expected result:** A Git push automatically updates the live application on the new EC2 server.

> This lab assumes the Jenkins controller/server from the earlier Jenkins lessons is already running and accessible. We will create a separate, new EC2 instance only for hosting the application. Do not install a second Jenkins controller on the deployment server.

---

# 1. Final architecture

```text
Developer
   |
   | 1. Create / edit code in VS Code
   | 2. git add, git commit, git push
   v
GitHub Repository
   |
   | 3. GitHub Webhook (HTTP POST)
   v
Existing Jenkins Server
   |
   | 4. Checkout source code
   | 5. Build Docker image
   | 6. Push image to Docker Hub
   | 7. SSH into deployment EC2
   v
New AWS EC2 Deployment Server
   |
   | 8. Pull image from Docker Hub
   | 9. Replace running container
   v
Docker Container
   |
   v
Web Application
   |
   v
Browser: http://DEPLOYMENT_EC2_PUBLIC_IP:8080
```

## Roles of each component

| Component | Responsibility |
|---|---|
| VS Code | Write and update application code |
| Git | Track code changes |
| GitHub | Store source code and send webhook |
| GitHub Webhook | Notify Jenkins about a push |
| Jenkins | Run the CI/CD pipeline |
| Docker | Package the application into an image |
| Docker Hub | Store the built image |
| New EC2 | Host the live application |

## Important distinction

- **Jenkins server:** The existing machine that runs Jenkins and executes the pipeline.
- **Deployment server:** The new EC2 instance that runs the application container.
- These are two separate servers in this project.

---

# 2. What students will learn

1. Launch a new Ubuntu EC2 instance.
2. Configure an EC2 Security Group.
3. Connect to EC2 using SSH.
4. Create a web application in VS Code.
5. Create a Dockerfile.
6. Push the project to GitHub.
7. Create a Docker Hub repository.
8. Configure Jenkins plugins and credentials.
9. Connect Jenkins to the new EC2 server using SSH.
10. Create a Jenkins Pipeline job using a Jenkinsfile.
11. Configure a GitHub webhook.
12. Trigger a pipeline automatically after a Git push.
13. Build and push a Docker image.
14. Deploy the image to the new EC2 server.
15. Verify the application in a browser.
16. Modify code and observe automatic deployment.
17. Troubleshoot common CI/CD errors.

---

# 3. Prerequisites

Before starting, confirm the following:

- Existing Jenkins server is running.
- Jenkins web interface is accessible.
- Jenkins server has Git, Docker CLI/engine, SSH client and required permissions.
- Jenkins can access GitHub and Docker Hub over the internet.
- A GitHub account is available.
- A Docker Hub account is available.
- An AWS account is available.
- VS Code is installed on the developer computer.
- Students know basic Git, Docker and Jenkins Pipeline commands.

## Check the Jenkins server

Log in to the Jenkins server using SSH and run:

```bash
git --version
docker --version
ssh -V
```

Check Docker:

```bash
sudo systemctl status docker
```

If Docker is not installed on the Jenkins machine, install it using the official Docker Engine instructions for the Jenkins server's Linux distribution. Add the Jenkins service account to the Docker group only if this is appropriate for your lab. Docker group membership grants highly privileged access to the host.

After changing group membership, restart the Jenkins service or start a new login session, then verify that the Jenkins job can execute:

```bash
sudo -u jenkins docker version
```

If your Jenkins service uses a different account, replace `jenkins` with that account. Do not continue until Jenkins itself can run Docker commands.

---

# 4. STEP 1 — Create a new AWS EC2 deployment server

Open AWS Console.

1. Search for **EC2**.
2. Select **Instances**.
3. Click **Launch instances**.
4. Enter the name:

```text
jenkins-deployment-server
```

5. Select an Ubuntu Server LTS AMI, preferably Ubuntu Server 24.04 LTS.
6. Select an instance type suitable for a small Docker web application, such as `t3.micro` if available and sufficient for your account and workload.
7. Select or create a key pair.
8. Keep the private key file safe. You will need it to connect to the server.
9. Configure the Security Group as described below.
10. Use an appropriate storage size, such as 20 GB for this lab.
11. Launch the instance.

Wait until the instance is running and its status checks have passed.

## Security Group inbound rules

Add these rules:

| Type | Port | Source | Purpose |
|---|---:|---|---|
| SSH | 22 | Your public IP | Administrator SSH access |
| Custom TCP | 8080 | Your IP for the lab | Open the application in a browser |

For a classroom demonstration where several students need access, use an appropriately restricted network range. Avoid leaving application ports open to the entire internet unless the application is intentionally public.

**Do not open SSH (22) to `0.0.0.0/0`.**

The deployment server does not need an inbound Jenkins port. Jenkins will connect to it over SSH.

## Find the new server's public IP

In EC2 → Instances, select the new instance and copy its **Public IPv4 address**.

Example:

```text
YOUR_DEPLOYMENT_EC2_PUBLIC_IP
```

Do not copy the example as an actual IP. Use the value shown in your AWS account.

---

# 5. STEP 2 — Connect to the new EC2 server

On the developer computer, open PowerShell or a terminal.

Move to the folder containing your downloaded `.pem` key.

Example:

```powershell
ssh -i "devops-key.pem" ubuntu@YOUR_DEPLOYMENT_EC2_PUBLIC_IP
```

If Windows reports that the private key permissions are too open, restrict access to the key file using Windows file properties or `icacls`.

After connecting, run:

```bash
whoami
hostname
cat /etc/os-release
```

Expected username:

```text
ubuntu
```

Update Ubuntu:

```bash
sudo apt update
sudo apt upgrade -y
```

Install basic tools:

```bash
sudo apt install -y curl wget git ca-certificates
```

---

# 6. STEP 3 — Install Docker on the new EC2 server

Use Docker's official Ubuntu installation instructions. The following is the Docker APT repository method.

Install prerequisites:

```bash
sudo apt update
sudo apt install -y ca-certificates curl
```

Create the keyring directory:

```bash
sudo install -m 0755 -d /etc/apt/keyrings
```

Download Docker's signing key:

```bash
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
```

Set permissions:

```bash
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

Add the Docker repository:

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Install Docker Engine and plugins:

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Start Docker:

```bash
sudo systemctl enable --now docker
```

Check:

```bash
sudo systemctl status docker
sudo docker --version
sudo docker run hello-world
```

The `hello-world` container should run successfully.

## Create a dedicated deployment user

Do not enable passwordless SSH or give the Jenkins key unrestricted root access.

Create a deployment user:

```bash
sudo adduser deploy
```

Give this user Docker access for this lab:

```bash
sudo usermod -aG docker deploy
```

The Docker group is effectively root-equivalent. Use a dedicated, restricted deployment host and key. For production, consider a controlled deployment mechanism rather than unrestricted Docker access.

Create a directory for deployment files if needed:

```bash
sudo mkdir -p /opt/webapp
sudo chown deploy:deploy /opt/webapp
```

Check the user:

```bash
id deploy
```

A new SSH login is required for updated group membership to take effect.

---

# 7. STEP 4 — Create the application in VS Code

On your local computer, create a project folder:

```text
jenkins-webhook-demo/
```

Open this folder in VS Code.

Create the following files:

```text
jenkins-webhook-demo/
|
|-- index.html
|-- style.css
|-- Dockerfile
|-- .dockerignore
|-- Jenkinsfile
|-- README.md
```

We will create a simple static web application served by Nginx.

## File 1: index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jenkins CI/CD Project</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <main class="card">
        <p class="tag">AUTOMATED CI/CD</p>
        <h1>Jenkins Deployment Project</h1>
        <h2>Version 1</h2>
        <p>
            This application was deployed automatically using
            GitHub Webhook, Jenkins, Docker and AWS EC2.
        </p>
        <button onclick="showMessage()">Test Application</button>
        <p id="message"></p>
    </main>

    <script>
        function showMessage() {
            document.getElementById("message").textContent =
                "The application is running successfully!";
        }
    </script>
</body>
</html>
```

## File 2: style.css

```css
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    min-height: 100vh;
    display: grid;
    place-items: center;
    padding: 20px;
    font-family: Arial, sans-serif;
    background: #eef2f7;
}

.card {
    width: min(650px, 100%);
    padding: 45px 30px;
    text-align: center;
    background: #ffffff;
    border-radius: 16px;
    box-shadow: 0 12px 35px rgba(0, 0, 0, 0.08);
}

.tag {
    color: #2563eb;
    font-size: 13px;
    font-weight: bold;
    letter-spacing: 2px;
}

h1 {
    color: #172554;
    font-size: clamp(26px, 5vw, 38px);
}

h2 {
    color: #16a34a;
}

p {
    line-height: 1.7;
    color: #475569;
}

button {
    padding: 13px 24px;
    color: #ffffff;
    background: #2563eb;
    border: 0;
    border-radius: 8px;
    cursor: pointer;
    font-size: 16px;
}

button:hover {
    background: #1d4ed8;
}

#message {
    font-weight: bold;
}
```

## File 3: Dockerfile

Create a file named exactly `Dockerfile` (no `.txt` extension).

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html
COPY style.css /usr/share/nginx/html/style.css

EXPOSE 80
```

Explanation:

| Instruction | Purpose |
|---|---|
| `FROM` | Uses the Nginx base image |
| `COPY` | Copies application files into the image |
| `EXPOSE` | Documents the container's HTTP port |

## File 4: .dockerignore

```text
.git
.gitignore
README.md
*.pem
.env
```

Never add passwords, private keys, AWS credentials or Docker Hub tokens to the application repository.

## File 5: Jenkinsfile

Create a file named exactly `Jenkinsfile`.

Replace the example values in the `environment` section with your own Docker Hub username, repository and deployment server public IP.

```groovy
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        IMAGE_NAME = "YOUR_DOCKERHUB_USERNAME/jenkins-webhook-demo"
        DEPLOY_HOST = "YOUR_DEPLOYMENT_EC2_PUBLIC_IP"
        DEPLOY_USER = "deploy"
        CONTAINER_NAME = "webapp"
        HOST_PORT = "8080"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                    docker tag ${IMAGE_NAME}:${BUILD_NUMBER} ${IMAGE_NAME}:latest
                '''
            }
        }

        stage('Login and Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_TOKEN" | docker login \
                          -u "$DOCKER_USER" --password-stdin

                        docker push ${IMAGE_NAME}:${BUILD_NUMBER}
                        docker push ${IMAGE_NAME}:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to New EC2') {
            steps {
                sshagent(credentials: ['deployment-ssh-key']) {
                    sh '''
                        ssh -o BatchMode=yes \
                            ${DEPLOY_USER}@${DEPLOY_HOST} \
                            "docker pull ${IMAGE_NAME}:${BUILD_NUMBER} &&
                             (docker stop ${CONTAINER_NAME} || true) &&
                             (docker rm ${CONTAINER_NAME} || true) &&
                             docker run -d \
                               --name ${CONTAINER_NAME} \
                               --restart unless-stopped \
                               -p ${HOST_PORT}:80 \
                               ${IMAGE_NAME}:${BUILD_NUMBER}"
                    '''
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                sshagent(credentials: ['deployment-ssh-key']) {
                    sh '''
                        ssh -o BatchMode=yes \
                            ${DEPLOY_USER}@${DEPLOY_HOST} \
                            "docker ps --filter name=${CONTAINER_NAME}"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Application deployed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check the Jenkins console output.'
        }
    }
}
```

### Understand the Jenkinsfile

| Stage | What happens |
|---|---|
| Checkout | Downloads the latest GitHub code |
| Build Docker Image | Creates a Docker image |
| Login and Push | Uploads the image to Docker Hub |
| Deploy to New EC2 | Connects through SSH and replaces the container |
| Verify Deployment | Checks that the container is running |

**Teaching note:** This is a beginner-friendly deployment pipeline. It stops and removes the previous container before starting the new one, so a short interruption may occur during deployment. A production pipeline should use health checks, controlled traffic switching and rollback.

The image tag uses the Jenkins build number so students can identify which build was deployed. The `latest` tag is also pushed for convenience, but the deployment uses the unique build-number tag.

---

# 8. STEP 5 — Create a GitHub repository and push code

Open GitHub.

1. Click **New repository**.
2. Repository name:

```text
jenkins-webhook-demo
```

3. Choose Public for this classroom exercise, or Private if you configure Jenkins with GitHub access credentials.
4. Do not initialize with a README if you have already created the project locally.
5. Click **Create repository**.

Open the VS Code terminal in the project directory.

Check:

```bash
git --version
```

Initialize Git:

```bash
git init
```

Set the branch name:

```bash
git branch -M main
```

Add files:

```bash
git add .
```

Commit:

```bash
git commit -m "Initial application for Jenkins webhook deployment"
```

Connect the GitHub repository:

```bash
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/jenkins-webhook-demo.git
```

Push:

```bash
git push -u origin main
```

Refresh GitHub. Confirm that these files are visible:

```text
index.html
style.css
Dockerfile
.dockerignore
Jenkinsfile
README.md
```

If Git asks you to authenticate, use the supported GitHub authentication flow, such as Git Credential Manager or a personal access token. Do not put a token directly in the Git remote URL or commit it to the repository.

---

# 9. STEP 6 — Create a Docker Hub repository

Open Docker Hub:

```text
https://hub.docker.com/
```

1. Sign in.
2. Select **Create repository**.
3. Repository name:

```text
jenkins-webhook-demo
```

4. Select Public for this beginner lab.
5. Create the repository.

The image name will be:

```text
YOUR_DOCKERHUB_USERNAME/jenkins-webhook-demo
```

Example format:

```text
student123/jenkins-webhook-demo
```

Use your own Docker Hub username in the Jenkinsfile.

## Create a Docker Hub access token

1. Open Docker Hub account settings.
2. Find Personal access tokens.
3. Create a token with the permissions required to push images.
4. Copy the token and store it securely.
5. Do not paste the token into GitHub or the Jenkinsfile.

---

# 10. STEP 7 — Configure SSH access from Jenkins to the new EC2

Jenkins needs to connect to the deployment server without asking for an interactive password.

We will create a dedicated SSH key for the Jenkins-to-deployment connection.

## 10.1 Generate the SSH key on the Jenkins server

Connect to the Jenkins server.

Run:

```bash
sudo -u jenkins mkdir -p /var/lib/jenkins/.ssh
sudo -u jenkins ssh-keygen -t ed25519 \
  -f /var/lib/jenkins/.ssh/deployment_key \
  -N ""
```

If the Jenkins home directory is different, use the actual Jenkins home directory. Check it in Jenkins system information or service configuration.

Display the public key:

```bash
sudo cat /var/lib/jenkins/.ssh/deployment_key.pub
```

Copy the complete public key line.

## 10.2 Add the public key to the deployment server

Connect to the new deployment EC2 using your original AWS key.

Run:

```bash
sudo mkdir -p /home/deploy/.ssh
sudo chmod 700 /home/deploy/.ssh
```

Open:

```bash
sudo nano /home/deploy/.ssh/authorized_keys
```

Paste the public key copied from the Jenkins server as a single line.

Save the file.

Set ownership and permissions:

```bash
sudo chown -R deploy:deploy /home/deploy/.ssh
sudo chmod 600 /home/deploy/.ssh/authorized_keys
```

## 10.3 Add the deployment private key to Jenkins credentials

On the Jenkins server, display the private key:

```bash
sudo cat /var/lib/jenkins/.ssh/deployment_key
```

Copy the entire private key, including the BEGIN and END lines.

In Jenkins:

1. Open **Manage Jenkins**.
2. Open **Credentials**.
3. Select the appropriate global or folder credential store.
4. Click **Add Credentials**.
5. Kind: **SSH Username with private key**.
6. Username:

```text
deploy
```

7. Private Key: select **Enter directly** and paste the private key.
8. ID:

```text
deployment-ssh-key
```

9. Save.

The ID must match the `credentialsId` in the Jenkinsfile.

**Security:** The private key is sensitive. Never commit it to GitHub, paste it into the Jenkinsfile, or share it with students. In a real environment, use a managed key and restricted access.

## 10.4 Configure SSH host verification

Jenkins should verify the deployment server's SSH host key.

On the Jenkins server, obtain the deployment server's SSH host key fingerprint through a trusted channel, such as the AWS instance console or an administrator-controlled process. Verify it before trusting it.

Add the verified host key to the Jenkins service account's `known_hosts` file. Do not blindly trust an unverified `ssh-keyscan` result.

Example file location:

```text
/var/lib/jenkins/.ssh/known_hosts
```

Ensure the file is owned by the Jenkins service account and is readable by it.

Test the SSH connection from the Jenkins server:

```bash
sudo -u jenkins ssh \
  -i /var/lib/jenkins/.ssh/deployment_key \
  deploy@YOUR_DEPLOYMENT_EC2_PUBLIC_IP \
  "docker ps"
```

If successful, Jenkins should display the Docker container list (which may be empty at this stage).

If you see `Permission denied`, check the public key in `authorized_keys`, username, file permissions and Security Group SSH rule.

If you see `Host key verification failed`, verify and correct the `known_hosts` entry. Do not disable host-key checking as a permanent solution.

---

# 11. STEP 8 — Configure Jenkins credentials

Open Jenkins.

## Credential 1: Docker Hub

Go to:

```text
Manage Jenkins
   → Credentials
   → Global credentials
   → Add Credentials
```

Enter:

| Field | Value |
|---|---|
| Kind | Username with password |
| Username | Your Docker Hub username |
| Password | Docker Hub access token |
| ID | `dockerhub-credentials` |
| Description | Docker Hub push credentials |

Save.

The ID must match:

```groovy
credentialsId: 'dockerhub-credentials'
```

## Credential 2: Deployment SSH key

If not already added, create:

| Field | Value |
|---|---|
| Kind | SSH Username with private key |
| Username | `deploy` |
| Private key | Jenkins deployment private key |
| ID | `deployment-ssh-key` |

Save.

---

# 12. STEP 9 — Install and verify Jenkins plugins

Open:

```text
Manage Jenkins
   → Plugins
   → Available plugins
```

Check whether these plugins are installed:

- Pipeline
- Git
- GitHub
- Credentials Binding
- SSH Agent

Install missing plugins and restart Jenkins if requested.

The exact plugin availability and names can vary with Jenkins versions. The pipeline also requires a working Docker installation on the Jenkins execution agent.

## Important Jenkins agent check

The Jenkinsfile uses:

```groovy
agent any
```

This means Jenkins can run the pipeline on any eligible agent. Ensure that the selected agent has:

- Git
- Docker
- SSH client
- SSH Agent plugin support

If the Jenkins controller is not intended to build workloads, configure a dedicated build agent and change the pipeline agent label accordingly.

---

# 13. STEP 10 — Create a Pipeline job in Jenkins

Open Jenkins Dashboard.

1. Click **New Item**.
2. Enter:

```text
github-webhook-deployment
```

3. Select **Pipeline**.
4. Click **OK**.

## Configure the Pipeline job

Under General, add a description:

```text
GitHub Webhook to Jenkins to Docker Hub to AWS EC2 deployment
```

Under **Build Triggers**, select:

```text
GitHub hook trigger for GITScm polling
```

Under **Pipeline**, select:

```text
Definition: Pipeline script from SCM
```

SCM:

```text
Git
```

Repository URL:

```text
https://github.com/YOUR_GITHUB_USERNAME/jenkins-webhook-demo.git
```

Credentials:

- For a public repository, credentials may be left as none.
- For a private repository, add an appropriate GitHub credential and select it.

Branch Specifier:

```text
*/main
```

Script Path:

```text
Jenkinsfile
```

Click **Save**.

## Run the first build manually

Click:

```text
Build Now
```

Open:

```text
Build History
   → Latest Build
   → Console Output
```

Watch the stages.

The first run is a setup test. If it fails, troubleshoot before configuring the webhook.

Expected stages:

```text
Checkout
Build Docker Image
Login and Push to Docker Hub
Deploy to New EC2
Verify Deployment
```

Expected final result:

```text
Finished: SUCCESS
```

---

# 14. STEP 11 — Configure the GitHub Webhook

Now connect GitHub to Jenkins.

## 14.1 Find the Jenkins public URL

Example:

```text
http://YOUR_JENKINS_PUBLIC_IP:8080/
```

Use your actual Jenkins URL.

For a classroom lab, Jenkins must be reachable by GitHub over the internet for webhook delivery. If Jenkins is behind a private network, configure a secure public endpoint or an appropriate webhook relay.

**Security warning:** Do not expose an unsecured Jenkins instance directly to the internet. Use HTTPS, authentication, firewall restrictions where possible, and current Jenkins security updates. A temporary classroom setup should be isolated and removed after use.

## 14.2 Open GitHub repository settings

Go to:

```text
GitHub
   → jenkins-webhook-demo
   → Settings
   → Webhooks
   → Add webhook
```

Configure:

| Field | Value |
|---|---|
| Payload URL | `https://YOUR_JENKINS_PUBLIC_HOST/github-webhook/` |
| Content type | `application/json` |
| Secret | Configure a strong shared secret if your webhook setup validates it |
| Which events? | Just the push event |
| Active | Checked |

For a lab using HTTP, the URL may look like:

```text
http://YOUR_JENKINS_PUBLIC_IP:8080/github-webhook/
```

However, HTTPS is strongly preferred. Use the correct externally reachable Jenkins URL, including the `/github-webhook/` path and trailing slash.

Click **Add webhook**.

## 14.3 Check webhook delivery

In GitHub:

```text
Repository
   → Settings
   → Webhooks
   → Select your webhook
   → Recent Deliveries
```

A successful delivery commonly shows an HTTP 200 response.

If delivery fails, check:

- Jenkins is running.
- GitHub can reach the Jenkins URL.
- The Jenkins URL and `/github-webhook/` path are correct.
- The Jenkins Security Group allows the required inbound connection.
- The GitHub plugin is installed.
- The Jenkins job has the GitHub hook trigger enabled.
- A reverse proxy, firewall or network rule is not blocking the request.

---

# 15. STEP 12 — Test automatic deployment

Now we will test the complete workflow.

Open the project in VS Code.

In `index.html`, change:

```html
<h2>Version 1</h2>
```

to:

```html
<h2>Version 2</h2>
```

Change the paragraph to:

```html
<p>
    Version 2 deployed automatically through GitHub Webhook and Jenkins.
</p>
```

Save the file.

Open the VS Code terminal:

```bash
git status
```

Add the changes:

```bash
git add .
```

Commit:

```bash
git commit -m "Update application to version 2"
```

Push:

```bash
git push origin main
```

## What should happen automatically?

```text
VS Code
   |
   | git push
   v
GitHub
   |
   | webhook event
   v
Jenkins
   |
   | detects push
   v
Pipeline starts
   |
   | checkout
   v
Docker build
   |
   v
Docker Hub push
   |
   v
SSH deployment
   |
   v
New EC2
   |
   v
New container
```

Students should not need to click **Build Now**.

---

# 16. STEP 13 — Verify the Jenkins build

Open Jenkins Dashboard.

Select:

```text
github-webhook-deployment
```

Check Build History.

A new build should appear after the GitHub push.

Open the build and select:

```text
Console Output
```

Verify that all stages are successful.

The build should show:

```text
Finished: SUCCESS
```

If the job does not start automatically, use the troubleshooting section below.

---

# 17. STEP 14 — Verify the Docker image

Open Docker Hub.

Go to:

```text
Repositories
   → jenkins-webhook-demo
```

Check the image tags.

You should see tags such as:

```text
1
2
latest
```

The numbers represent Jenkins build numbers. Your actual build numbers may differ.

---

# 18. STEP 15 — Verify the application on the new EC2

Connect to the new deployment server:

```bash
ssh -i "devops-key.pem" ubuntu@YOUR_DEPLOYMENT_EC2_PUBLIC_IP
```

Check the running container:

```bash
sudo docker ps
```

Check the image:

```bash
sudo docker images
```

Check logs:

```bash
sudo docker logs webapp
```

Test from the EC2 terminal:

```bash
curl http://localhost:8080
```

You should see the HTML response containing:

```text
Version 2
```

Open the browser:

```text
http://YOUR_DEPLOYMENT_EC2_PUBLIC_IP:8080
```

The updated Version 2 page should appear.

If the browser cannot connect, check:

1. EC2 instance is running.
2. Docker container is running.
3. Container port 80 is mapped to host port 8080.
4. Security Group permits inbound TCP 8080 from your client IP.
5. The application is listening inside the container.

---

# 19. STEP 16 — Perform another automatic update

Now change the application to Version 3.

In VS Code, change:

```html
<h2>Version 2</h2>
```

to:

```html
<h2>Version 3</h2>
```

Commit and push:

```bash
git add .
git commit -m "Update application to version 3"
git push origin main
```

Observe:

1. GitHub receives the push.
2. GitHub sends a webhook.
3. Jenkins starts a new build.
4. Jenkins builds a new image with a new build-number tag.
5. Jenkins pushes the image to Docker Hub.
6. Jenkins connects to the new EC2.
7. The old container is replaced.
8. The new application becomes available.

Refresh:

```text
http://YOUR_DEPLOYMENT_EC2_PUBLIC_IP:8080
```

You should see Version 3.

This proves automatic deployment is working.

---

# 20. Understand the difference between CI and CD

## Continuous Integration (CI)

```text
Developer
   |
   v
GitHub
   |
   v
Jenkins
   |
   v
Checkout
   |
   v
Build Docker Image
   |
   v
Push Image
```

CI automatically checks out and builds the updated application.

## Continuous Deployment (CD)

```text
Docker Hub
   |
   v
Deployment Server
   |
   v
Pull Image
   |
   v
Run Container
   |
   v
Live Application
```

CD deploys the newly built image to the target server.

In this project, CI and CD are connected in one Jenkins pipeline.

---

# 21. Troubleshooting

## Problem 1 — GitHub push does not trigger Jenkins

Check:

- GitHub webhook is active.
- Recent Deliveries shows a successful response.
- Jenkins job has `GitHub hook trigger for GITScm polling` enabled.
- GitHub plugin is installed.
- Jenkins is publicly reachable using the configured webhook URL.
- Repository URL and branch are correct.

Try a manual build to separate pipeline problems from webhook problems.

## Problem 2 — Jenkins says `docker: command not found`

Check on the Jenkins agent:

```bash
docker --version
```

If missing, install Docker on the machine that runs the build.

Check the Jenkins account:

```bash
sudo -u jenkins docker version
```

If permission is denied, inspect Docker socket permissions and the Jenkins service account's group membership. Restart Jenkins after changing group membership.

## Problem 3 — Docker Hub login fails

Check:

- Docker Hub username is correct.
- Access token is correct.
- Token has image push permissions.
- Jenkins credential ID is exactly `dockerhub-credentials`.

Do not use your Docker Hub account password if an access token is available.

## Problem 4 — SSH permission denied

Check the deployment user:

```bash
id deploy
```

Check authorized keys:

```bash
sudo cat /home/deploy/.ssh/authorized_keys
```

Check permissions:

```bash
sudo ls -ld /home/deploy/.ssh
sudo ls -l /home/deploy/.ssh/authorized_keys
```

Check Jenkins SSH credential ID:

```text
deployment-ssh-key
```

Check that Jenkins is using the correct private key and that the corresponding public key is installed for `deploy`.

## Problem 5 — SSH host key verification failed

Check the deployment server host key in the Jenkins service account's `known_hosts` file. Verify the server fingerprint through a trusted channel before updating the entry.

Do not permanently disable SSH host-key verification.

## Problem 6 — Docker permission denied on deployment server

Connect as an administrator and run:

```bash
sudo usermod -aG docker deploy
```

Log out and reconnect as `deploy`, then check:

```bash
id
docker ps
```

Remember that Docker group membership is highly privileged.

## Problem 7 — Application is not opening in browser

Check:

```bash
sudo docker ps
```

Check logs:

```bash
sudo docker logs webapp
```

Check port mapping:

```bash
sudo docker port webapp
```

Expected mapping:

```text
80/tcp -> 0.0.0.0:8080
```

Check the EC2 Security Group inbound rule for TCP 8080.

## Problem 8 — Docker image push is denied

Check that the image name uses your own Docker Hub username:

```text
YOUR_DOCKERHUB_USERNAME/jenkins-webhook-demo
```

Check that the repository exists and that the token has push permissions.

## Problem 9 — Pipeline cannot find Jenkinsfile

Check:

```text
Repository root
   |
   +--- Jenkinsfile
```

The file must be named exactly `Jenkinsfile`, with capital J and no `.txt` extension.

Check the Pipeline Script Path:

```text
Jenkinsfile
```

---

# 22. Useful commands for students

## Git

```bash
git status
git add .
git commit -m "Update application"
git push origin main
git log --oneline
```

## Docker on Jenkins

```bash
docker images
docker ps
docker build -t test-image .
docker run -d -p 8080:80 test-image
```

## Docker on deployment EC2

```bash
docker ps
docker images
docker pull YOUR_DOCKERHUB_USERNAME/jenkins-webhook-demo:latest
docker logs webapp
docker inspect webapp
```

## Linux / EC2

```bash
whoami
hostname
free -h
df -h
ip a
sudo systemctl status docker
```

---

# 23. Student practical assignment

Ask students to complete these tasks independently.

| No. | Task | Expected result |
|---:|---|---|
| 1 | Launch a new Ubuntu EC2 | New deployment server created |
| 2 | Install Docker | Docker runs successfully |
| 3 | Create HTML/CSS application | Application works locally |
| 4 | Create Dockerfile | Docker image builds |
| 5 | Push source code to GitHub | Files visible in repository |
| 6 | Create Docker Hub repository | Repository available |
| 7 | Configure Jenkins credentials | Credentials saved securely |
| 8 | Create Jenkins Pipeline job | Job created |
| 9 | Configure GitHub webhook | Push event reaches Jenkins |
| 10 | Push Version 2 | Pipeline starts automatically |
| 11 | Deploy to EC2 | New container runs |
| 12 | Push Version 3 | Live application updates |

## Challenge 1 — Change the application

Add a new section:

```html
<h2>Our DevOps Technologies</h2>
<p>Linux | Git | Docker | Jenkins | AWS</p>
```

Push the change and verify automatic deployment.

## Challenge 2 — Change the deployment port

Change the host port from `8080` to `9090`.

Update the Jenkinsfile and EC2 Security Group.

Verify:

```text
http://YOUR_DEPLOYMENT_EC2_PUBLIC_IP:9090
```

## Challenge 3 — Troubleshoot a failed build

Intentionally introduce a Dockerfile error.

Push the change.

Observe the Jenkins failure and identify the stage that failed.

Fix the Dockerfile and push again.

---

# 24. Final project checklist

- [ ] New AWS EC2 server created.
- [ ] Ubuntu updated.
- [ ] Docker installed on deployment server.
- [ ] Deployment user created.
- [ ] Application created in VS Code.
- [ ] Dockerfile created.
- [ ] GitHub repository created.
- [ ] Application pushed to GitHub.
- [ ] Docker Hub repository created.
- [ ] Jenkins can build Docker images.
- [ ] Docker Hub credentials configured.
- [ ] SSH key configured.
- [ ] Jenkins can connect to deployment EC2.
- [ ] Jenkins Pipeline job created.
- [ ] Jenkinsfile loaded from GitHub.
- [ ] GitHub webhook configured.
- [ ] Webhook delivery successful.
- [ ] Git push triggers Jenkins automatically.
- [ ] Docker image pushed successfully.
- [ ] Application deployed on new EC2.
- [ ] Browser displays the updated version.

---

# 25. Final architecture recap

```text
                DEVELOPER
                    |
                    v
                VS CODE
                    |
                    v
                 GIT PUSH
                    |
                    v
              GITHUB REPOSITORY
                    |
                    v
              GITHUB WEBHOOK
                    |
                    v
             JENKINS PIPELINE
                    |
           +--------+--------+
           |        |        |
           v        v        v
        Checkout  Docker   Credentials
                  Build
                    |
                    v
                DOCKER HUB
                    |
                    v
              SSH DEPLOYMENT
                    |
                    v
              NEW AWS EC2
                    |
                    v
              DOCKER CONTAINER
                    |
                    v
              LIVE APPLICATION
```

## What students should be able to explain in an interview

**Question: What happens when a developer pushes code to GitHub in your project?**

Answer:

"When a developer pushes code to the GitHub repository, GitHub sends a webhook notification to Jenkins. Jenkins detects the push and starts the configured pipeline. The pipeline checks out the latest source code, builds a Docker image and pushes it to Docker Hub. Jenkins then connects to the deployment EC2 server using SSH. The deployment server pulls the new image and runs the updated container. Finally, we verify the application through the browser."

---

# 26. Cleanup and AWS cost control

When the lab is complete:

1. Stop or terminate the new deployment EC2 instance if it is no longer needed.
2. Remove unused Docker images and containers if keeping the server.
3. Remove temporary Jenkins jobs and credentials only when they are no longer needed.
4. Remove temporary GitHub webhook configuration if the project is finished.
5. Review any attached storage, Elastic IPs, snapshots and other billable AWS resources.

**Important:** Stopping an EC2 instance may not stop all charges. EBS storage and some allocated resources can continue to incur costs. Review the AWS billing console.

---

# 27. Official documentation

Use these official references when teaching or troubleshooting:

- AWS EC2: https://docs.aws.amazon.com/ec2/
- Ubuntu on AWS: https://ubuntu.com/server/docs
- Docker Engine on Ubuntu: https://docs.docker.com/engine/install/ubuntu/
- Docker Hub: https://docs.docker.com/docker-hub/
- Jenkins Pipeline: https://www.jenkins.io/doc/book/pipeline/
- Jenkins GitHub integration: https://plugins.jenkins.io/github/
- Jenkins SSH Agent plugin: https://plugins.jenkins.io/ssh-agent/
- GitHub Webhooks: https://docs.github.com/en/webhooks
- GitHub repository webhooks: https://docs.github.com/en/webhooks/using-webhooks/creating-webhooks

---

**Project completion:** Students have built an automatic CI/CD workflow in which a GitHub push triggers Jenkins and deploys a Dockerized application to a separate, newly created AWS EC2 server.
