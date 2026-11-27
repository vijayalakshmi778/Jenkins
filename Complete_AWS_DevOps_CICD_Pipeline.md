# Complete AWS DevOps CI/CD Pipeline — From Zero to Automatic Kubernetes Deployment

## Windows VS Code → GitHub Webhook → Jenkins → Docker → Docker Hub → Kubernetes (k3s) on AWS EC2 Ubuntu

**Audience:** Beginner DevOps learners  
**Starting point:** You do not have an existing server. This lab creates a new AWS EC2 Ubuntu server from scratch.  
**Final goal:** Edit code in VS Code on your Windows computer, push it to GitHub, let the GitHub webhook trigger Jenkins, build and push a Docker image, and deploy the new version to Kubernetes running on your AWS Ubuntu EC2 server.

---

# 1. Final architecture

We will use **one new AWS EC2 Ubuntu server** for this beginner lab. Jenkins, Docker Engine and k3s Kubernetes will run on that EC2 instance.

```text
YOUR WINDOWS COMPUTER
┌────────────────────────────────────────────┐
│ VS Code                                    │
│ Application source: HTML / CSS / JS        │
│ Git: add → commit → push                   │
└──────────────────────┬─────────────────────┘
                       │ HTTPS git push
                       ▼
              ┌──────────────────┐
              │ GitHub Repository│
              └────────┬─────────┘
                       │ push webhook
                       ▼
              ┌──────────────────┐
              │ Cloudflare Tunnel│
              │ temporary HTTPS  │
              └────────┬─────────┘
                       │ forwards to Jenkins
                       ▼
┌────────────────────────────────────────────────────────┐
│              AWS EC2 — UBUNTU SERVER                    │
│                                                        │
│  ┌────────────────┐     ┌───────────────────────────┐  │
│  │ Jenkins        │────▶│ Docker Engine              │  │
│  │ Pipeline       │     │ Build application image    │  │
│  └───────┬────────┘     └─────────────┬─────────────┘  │
│          │                            │                │
│          │ kubectl                    │ docker push    │
│          ▼                            ▼                │
│  ┌────────────────┐          ┌──────────────────────┐  │
│  │ Kubernetes     │          │ Docker Hub           │  │
│  │ k3s            │◀─────────│ Image repository     │  │
│  │ Deployment     │  pull    └──────────────────────┘  │
│  │ Pods           │                                   │
│  │ Service        │                                   │
│  └───────┬────────┘                                   │
└──────────┼─────────────────────────────────────────────┘
           │ NodePort 30080
           ▼
http://EC2_PUBLIC_IP:30080
           │
           ▼
      Your browser
```

## Where does each tool run?

| Tool | Location | Purpose |
|---|---|---|
| VS Code | Windows computer | Edit application code |
| Git | Windows computer | Commit and push code |
| GitHub | Cloud | Source code and webhook |
| AWS EC2 | AWS cloud | The Ubuntu server |
| Jenkins | AWS Ubuntu EC2 | CI/CD automation |
| Docker Engine | AWS Ubuntu EC2 | Build application images |
| Docker Hub | Cloud | Store versioned images |
| Kubernetes (k3s) | Same AWS Ubuntu EC2 | Run application Pods |
| Cloudflare Tunnel | AWS Ubuntu EC2 | Let GitHub reach Jenkins without opening port 8080 publicly |

**Important:** Docker Engine and k3s are both installed on the EC2 server, but k3s uses its own containerd runtime to run Kubernetes Pods. Jenkins builds and pushes images using Docker. Kubernetes pulls those images from Docker Hub. This is intentional.

---

# 2. AWS server requirements

## 2.1 Recommended EC2 configuration

For a beginner training lab that runs Jenkins, Docker and a small single-node Kubernetes cluster together:

| Setting | Recommended value |
|---|---|
| Instance name | `devops-cicd-server` |
| Operating system | Ubuntu Server 24.04 LTS |
| Architecture | 64-bit x86 (AMD64) |
| Instance type | `t3.large` |
| vCPU | 2 |
| RAM | 8 GiB |
| Root storage | 50 GB gp3 |
| Storage encryption | Default AWS encryption |
| Public IPv4 | Enabled |
| Region | Mumbai (`ap-south-1`) is a reasonable choice for Tamil Nadu |
| Key pair | Create a new RSA `.pem` key |
| Security group | Create a dedicated security group |

A `t3.large` is a practical learning-lab starting point, not a production sizing guarantee. Jenkins recommends at least 4 GB RAM and 50 GB disk for a small team, and K3s lists 2 CPU cores and 2 GB RAM as the baseline for a server node before considering application workloads. If you plan to run several projects, multiple replicas or heavier builds, consider a larger instance such as `t3.xlarge`.

**AWS billing warning:** EC2, EBS storage and public IPv4 can incur charges. Do not assume this setup is free-tier eligible. Check the current price for your selected region and instance type before launching. Create an AWS Budget alert before starting if possible. A budget alert is a notification, not a hard spending cap.

---

# 3. Prepare your AWS account and cost alert

## 3.1 Sign in to AWS

1. Open the AWS Management Console: `https://console.aws.amazon.com/`.
2. Sign in to your AWS account.
3. Confirm that your account has permission to create EC2 instances, key pairs, security groups and EBS volumes.
4. Select the region **Asia Pacific (Mumbai) — ap-south-1** in the top-right region selector.

You can use another region, but make sure you use the same region for the EC2 instance and related networking resources.

## 3.2 Create a budget alert (recommended)

1. Open **Billing and Cost Management**.
2. Open **Budgets**.
3. Choose **Create budget**.
4. Choose a cost budget.
5. Set a monthly budget amount that you are comfortable with.
6. Add an email alert, for example at 80% of the budget.
7. Create the budget.

The alert does not automatically stop your EC2 instance. You must monitor usage yourself.

---

# 4. Create a new Ubuntu EC2 instance

This is the server creation stage. Do not skip it.

## 4.1 Open EC2

1. In AWS Console search, type **EC2**.
2. Open **EC2**.
3. Confirm region is **Asia Pacific (Mumbai) ap-south-1**.
4. In the EC2 Dashboard, click **Launch instance**.

## 4.2 Configure the instance name

Under **Name and tags**:

- Name: `devops-cicd-server`

## 4.3 Select Ubuntu AMI

Under **Application and OS Images (Amazon Machine Image)**:

1. Select **Ubuntu**.
2. Select **Ubuntu Server 24.04 LTS**.
3. Select the 64-bit x86 architecture / AMD64 image.
4. Confirm it is the official Ubuntu image.

Do not choose Windows Server or Amazon Linux for this lab. The instructions below are for Ubuntu.

## 4.4 Select instance type

Under **Instance type**:

- Select `t3.large` for the recommended lab setup.

If it is unavailable in the selected Availability Zone or region, choose an equivalent supported instance with at least 2 vCPU and 8 GiB RAM. Review the hourly price before launching.

## 4.5 Create a key pair

Under **Key pair (login)**:

1. Click **Create new key pair**.
2. Key pair name: `devops-cicd-key`.
3. Key pair type: **RSA**.
4. Private key file format: `.pem`.
5. Click **Create key pair**.
6. Your browser downloads `devops-cicd-key.pem`.

**Very important:**
- Keep this `.pem` file safe.
- Do not upload it to GitHub.
- Do not send it to students or other people.
- Do not store it inside the application project folder.
- AWS does not let you download the same private key again after creation.

## 4.6 Configure network settings and security group

Under **Network settings**:

1. Choose your default VPC unless you have a specific networking design.
2. Select a public subnet.
3. Enable **Auto-assign public IP**.
4. Choose **Create security group**.
5. Security group name: `devops-cicd-sg`.
6. Description: `Security group for Jenkins and Kubernetes DevOps lab`.

Configure inbound rules as follows:

| Type | Protocol | Port | Source | Purpose |
|---|---|---:|---|---|
| SSH | TCP | 22 | My IP | Connect from your computer |
| Custom TCP | TCP | 30080 | My IP | Open the demo application |
| HTTP | TCP | 80 | Not required for this lab | Do not add unless you later host a website on port 80 |
| Custom TCP | TCP | 8080 | Do not add | Jenkins will be reached through Cloudflare Tunnel |
| Custom TCP | TCP | 6443 | Do not add | Kubernetes API should not be public |

For the application port `30080`, use **My IP** for private testing. If you deliberately want students or other people to view the demo from different networks, you can temporarily set the source to `0.0.0.0/0`, but that makes the demo website publicly reachable. Restrict it again after the demonstration.

**Never expose SSH (22) to `0.0.0.0/0` if you can avoid it.** Use My IP. Do not expose Jenkins port 8080 or Kubernetes API port 6443 to the internet for this lab.

## 4.7 Configure storage

Under **Configure storage**:

- Root volume: `50 GiB`
- Volume type: `gp3`
- Delete on termination: enabled for the lab (default is usually enabled)

The 50 GB recommendation gives room for Jenkins data, Docker images, Kubernetes images, logs and builds. Monitor disk usage.

## 4.8 Review and launch

1. Review AMI, instance type, key pair, security group and storage.
2. Confirm the estimated charges.
3. Click **Launch instance**.
4. Click **View all instances**.
5. Wait until:
   - Instance state: `Running`
   - Status checks: `2/2 checks passed`

## 4.9 Copy the public IP

1. Select the instance.
2. Copy **Public IPv4 address**.
3. Save it temporarily in your lab notes.

Example only:

```text
EC2_PUBLIC_IP = 13.xxx.xxx.xxx
```

Do not copy the example IP. Use the actual address displayed for your instance.

---

# 5. Connect to AWS Ubuntu from Windows

## 5.1 Open PowerShell

On your Windows computer:

1. Press Start.
2. Search for **PowerShell**.
3. Open PowerShell.
4. Go to the folder where the `.pem` key was downloaded.

For example:

```powershell
cd $env:USERPROFILE\Downloads
```

## 5.2 Connect using SSH

Run:

```powershell
ssh -i ".\devops-cicd-key.pem" ubuntu@YOUR_EC2_PUBLIC_IP
```

Replace `YOUR_EC2_PUBLIC_IP` with your actual EC2 public IP.

Example format:

```powershell
ssh -i ".\devops-cicd-key.pem" ubuntu@13.xxx.xxx.xxx
```

When asked whether to continue connecting, type:

```text
yes
```

You should now see an Ubuntu terminal prompt.

The default username for the official Ubuntu EC2 AMI is usually:

```text
ubuntu
```

## 5.3 If SSH reports a key permission error

Use Windows file permissions to restrict the key file:

```powershell
icacls .\devops-cicd-key.pem /inheritance:r
icacls .\devops-cicd-key.pem /grant:r "$($env:USERNAME):(R)"
```

Then retry SSH.

## 5.4 Verify the server

Run inside the EC2 SSH session:

```bash
whoami
hostname
hostname -I
cat /etc/os-release
free -h
df -h
nproc
```

Expected:
- User: `ubuntu`
- OS: Ubuntu 24.04 LTS
- CPU and RAM close to the selected EC2 instance configuration

**Terminal distinction:**
- PowerShell = your Windows computer.
- SSH terminal = AWS Ubuntu server.
- Run Linux installation commands in the SSH terminal unless a step explicitly says otherwise.

---

# 6. Update Ubuntu and install basic utilities

Run inside the AWS Ubuntu SSH terminal:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y curl wget git unzip zip ca-certificates gnupg lsb-release apt-transport-https software-properties-common
```

Check Git:

```bash
git --version
```

Check curl:

```bash
curl --version
```

Set a useful hostname:

```bash
sudo hostnamectl set-hostname devops-cicd-server
hostname
```

If the SSH session disconnects after a reboot or network change, reconnect from PowerShell using the same SSH command.

---

# 7. Install Docker Engine on AWS Ubuntu

Docker Engine will be used by Jenkins to build and push application images.

## 7.1 Add Docker's official GPG key

Run on AWS Ubuntu:

```bash
sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc

sudo chmod a+r /etc/apt/keyrings/docker.asc
```

## 7.2 Add Docker's official repository

```bash
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

Update package lists:

```bash
sudo apt update
```

## 7.3 Install Docker Engine

```bash
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

## 7.4 Start and enable Docker

```bash
sudo systemctl enable docker
sudo systemctl start docker
sudo systemctl status docker
```

Press `q` to exit the status screen.

## 7.5 Test Docker

```bash
sudo docker run hello-world
```

Expected: Docker downloads the hello-world image and prints a successful message.

Check:

```bash
sudo docker version
sudo docker info
sudo docker images
```

## 7.6 Allow the Ubuntu user to run Docker without sudo (optional)

```bash
sudo usermod -aG docker ubuntu
```

Log out and reconnect to SSH for the group change to take effect. Then test:

```bash
docker ps
```

**Security note:** Membership in the Docker group is effectively root-level access to the server. Do not add untrusted users to this group.

---

# 8. Install Java 21

Jenkins requires a supported Java runtime. This lab uses Java 21.

Run:

```bash
sudo apt update
sudo apt install -y fontconfig openjdk-21-jre
```

Verify:

```bash
java -version
```

You should see Java 21.

---

# 9. Install Jenkins LTS on AWS Ubuntu

Jenkins will be the automation server.

## 9.1 Add the official Jenkins LTS repository key

Run:

```bash
sudo mkdir -p /etc/apt/keyrings

sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
```

## 9.2 Add the Jenkins LTS repository

```bash
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" \
  | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
```

Update:

```bash
sudo apt update
```

## 9.3 Install Jenkins

```bash
sudo apt install -y jenkins
```

## 9.4 Start Jenkins

```bash
sudo systemctl enable jenkins
sudo systemctl start jenkins
sudo systemctl status jenkins
```

Check whether Jenkins is listening:

```bash
sudo ss -lntp | grep 8080
```

Jenkins normally listens on port 8080.

## 9.5 Open Jenkins from your computer

For this lab, we will use a temporary Cloudflare Tunnel later. Do not add port 8080 to the EC2 security group's inbound rules.

At this point, you can test Jenkins locally on the server:

```bash
curl -I http://localhost:8080
```

A response such as `HTTP/1.1 403` or `HTTP/1.1 200` confirms that a web service is responding. The first setup page will be opened through the tunnel after that is configured.

## 9.6 Get the initial administrator password

Run on AWS Ubuntu:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Copy the password temporarily. Do not put it in GitHub.

---

# 10. Configure Jenkins first-time setup

We will create the public HTTPS tunnel in Section 17. You can finish the installation first, then open Jenkins through the tunnel.

When the Jenkins setup page opens:

1. Paste the initial administrator password.
2. Click **Continue**.
3. Select **Install suggested plugins**.
4. Wait for the plugins to install.
5. Create your first administrator user.
6. Set a strong password.
7. Confirm the Jenkins URL.
8. Save and Finish.

## 10.1 Verify required plugins

Go to **Manage Jenkins → Plugins → Installed plugins**.

Check for:

- Git
- GitHub
- Pipeline
- Credentials Binding

Install any missing plugins from **Available plugins**. Restart Jenkins if requested.

## 10.2 Jenkins service commands

```bash
sudo systemctl status jenkins
sudo systemctl restart jenkins
sudo systemctl stop jenkins
sudo systemctl start jenkins
```

Jenkins logs:

```bash
sudo journalctl -u jenkins -f
```

Press `Ctrl+C` to exit log viewing.

---

# 11. Install Kubernetes using K3s on the same EC2

For this single-server beginner lab, use **K3s**. It is a lightweight Kubernetes distribution suitable for a small lab cluster.

K3s includes its own containerd runtime. It does not use the Docker Engine daemon to run Kubernetes Pods.

## 11.1 Check server resources

```bash
free -h
nproc
df -h
```

Make sure the instance has enough free memory and disk space.

## 11.2 Install K3s

Run on AWS Ubuntu:

```bash
curl -sfL https://get.k3s.io | sh -
```

Wait for installation to finish.

## 11.3 Check K3s service

```bash
sudo systemctl status k3s
```

## 11.4 Check Kubernetes nodes

```bash
sudo k3s kubectl get nodes
```

The node should eventually show:

```text
STATUS: Ready
```

## 11.5 Make kubectl available as a normal command

The K3s installation normally creates a kubectl command link. Check:

```bash
which kubectl
kubectl version --client
```

If the `kubectl` command is not found, use:

```bash
sudo k3s kubectl get nodes
```

You can also create a link if it does not already exist:

```bash
sudo ln -s /usr/local/bin/k3s /usr/local/bin/kubectl
```

Then verify:

```bash
kubectl version --client
```

## 11.6 Check system Pods

```bash
sudo k3s kubectl get pods -A
```

Wait for system Pods to become Ready.

## 11.7 Create the application namespace

```bash
sudo k3s kubectl create namespace devops-demo
sudo k3s kubectl get namespaces
```

---

# 12. Configure Jenkins access to Docker

Jenkins runs under the Linux account named `jenkins`. The pipeline must be able to use the Docker CLI and Docker daemon.

## 12.1 Confirm Docker group

```bash
getent group docker
ls -l /var/run/docker.sock
```

Docker's socket is normally owned by `root` and the `docker` group.

## 12.2 Add Jenkins to Docker group

```bash
sudo usermod -aG docker jenkins
```

Restart Jenkins:

```bash
sudo systemctl restart jenkins
```

## 12.3 Test Docker as Jenkins

```bash
sudo -u jenkins -H docker version
sudo -u jenkins -H docker info
```

Both commands must work.

If you see permission denied:
1. Check `getent group docker`.
2. Check `ls -l /var/run/docker.sock`.
3. Check `id jenkins`.
4. Confirm Jenkins was restarted after the group change.

Do not expose the Docker daemon on a public TCP port.

**Security warning:** Access to Docker is highly privileged. This group membership is for this isolated learning server only.

---

# 13. Configure Jenkins access to Kubernetes

Jenkins must be able to run `kubectl` against the K3s cluster.

## 13.1 Find the K3s kubeconfig

K3s normally stores its administrative kubeconfig at:

```text
/etc/rancher/k3s/k3s.yaml
```

Check:

```bash
sudo ls -l /etc/rancher/k3s/k3s.yaml
```

## 13.2 Create Jenkins kubeconfig directory

```bash
sudo install -d -o jenkins -g jenkins -m 0700 /var/lib/jenkins/.kube
```

## 13.3 Copy kubeconfig to Jenkins home

```bash
sudo cp /etc/rancher/k3s/k3s.yaml /var/lib/jenkins/.kube/config

sudo chown jenkins:jenkins /var/lib/jenkins/.kube/config

sudo chmod 0600 /var/lib/jenkins/.kube/config
```

The copied configuration uses the local API endpoint on the same EC2 server, which is suitable because Jenkins and K3s are running on the same host.

## 13.4 Test Kubernetes access as Jenkins

```bash
sudo -u jenkins -H kubectl config current-context

sudo -u jenkins -H kubectl get nodes

sudo -u jenkins -H kubectl get namespaces
```

All three commands must work.

If `kubectl` cannot connect, inspect:

```bash
sudo -u jenkins -H kubectl config view --minify
sudo systemctl status k3s
```

Do not open port 6443 to the internet to fix a local kubeconfig issue.

**Security note:** The K3s default kubeconfig is an administrator credential. Giving it to Jenkins grants broad cluster control. This is acceptable only for this single-user learning lab. A production pipeline should use a dedicated Kubernetes ServiceAccount and least-privilege RBAC permissions.

---

# 14. Create the application on your Windows computer

The source code will be written locally in VS Code and pushed to GitHub. Jenkins will download it from GitHub on the EC2 server.

## 14.1 Install Git on Windows

If Git is not installed, install Git for Windows from the official Git website.

Open PowerShell and verify:

```powershell
git --version
```

## 14.2 Create a project folder

Create:

```text
devops-cicd-webapp
```

Open this folder in VS Code.

Create the following files:

```text
devops-cicd-webapp/
│
├── index.html
├── style.css
├── script.js
├── Dockerfile
├── .dockerignore
├── deployment.yaml
├── service.yaml
├── Jenkinsfile
└── README.md
```

## 14.3 Create `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>AWS DevOps CI/CD Project</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <main class="card">
    <p class="tag">AUTOMATED CI/CD DEPLOYMENT</p>
    <h1>My DevOps Application</h1>
    <h2 id="version">Version 1</h2>
    <p>This application is deployed using GitHub, Jenkins, Docker and Kubernetes.</p>
    <button id="testButton">Test Application</button>
    <p id="message" role="status"></p>
    <footer>Running on Kubernetes on AWS EC2 Ubuntu</footer>
  </main>
  <script src="script.js"></script>
</body>
</html>
```

## 14.4 Create `style.css`

```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  display: grid;
  place-items: center;
  padding: 24px;
  font-family: Arial, sans-serif;
  background: #eef3f9;
  color: #172033;
}

.card {
  width: min(720px, 100%);
  padding: 44px 32px;
  text-align: center;
  background: #ffffff;
  border-radius: 18px;
  box-shadow: 0 12px 40px rgba(25, 45, 80, 0.12);
}

.tag {
  color: #2563eb;
  font-weight: bold;
  letter-spacing: 2px;
}

h1 {
  font-size: clamp(30px, 5vw, 46px);
}

h2 {
  color: #2563eb;
}

p {
  line-height: 1.7;
}

button {
  margin: 18px 0;
  padding: 13px 22px;
  border: 0;
  border-radius: 8px;
  background: #2563eb;
  color: #ffffff;
  font-size: 16px;
  cursor: pointer;
}

button:hover {
  background: #1d4ed8;
}

footer {
  margin-top: 28px;
  color: #64748b;
  font-size: 13px;
}
```

## 14.5 Create `script.js`

```javascript
const button = document.getElementById("testButton");
const message = document.getElementById("message");

button.addEventListener("click", () => {
  message.textContent = "Success! The application is running.";
});
```

## 14.6 Create `Dockerfile`

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html
COPY style.css /usr/share/nginx/html/style.css
COPY script.js /usr/share/nginx/html/script.js

EXPOSE 80
```

## 14.7 Create `.dockerignore`

```text
.git
.gitignore
README.md
```

## 14.8 Create `README.md`

```markdown
# AWS DevOps CI/CD Web Application

A static web application deployed through a complete CI/CD pipeline.

## Technologies

- HTML, CSS, JavaScript
- Git and GitHub
- Jenkins
- Docker
- Docker Hub
- Kubernetes (K3s)
- AWS EC2 Ubuntu

## Pipeline

VS Code → GitHub → Webhook → Jenkins → Docker Hub → Kubernetes

## Application

The application is exposed using a Kubernetes NodePort Service.
```

Save all files.

---

# 15. Create GitHub repository and push source code

## 15.1 Create GitHub repository

On GitHub:

1. Sign in.
2. Click **New repository**.
3. Repository name: `devops-cicd-webapp`.
4. Select Public or Private.
5. If your local project already has files, do not initialize the repository with another README.
6. Click **Create repository**.
7. Copy the HTTPS repository URL.

Example:

```text
https://github.com/YOUR_GITHUB_USERNAME/devops-cicd-webapp.git
```

## 15.2 Open VS Code terminal

In VS Code:

- Select **Terminal → New Terminal**.
- Confirm the terminal is inside the `devops-cicd-webapp` folder.

## 15.3 Initialize Git

Run:

```bash
git init
git branch -M main
git add .
git status
git commit -m "Initial DevOps CI/CD application"
```

## 15.4 Add GitHub remote

Replace the username:

```bash
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/devops-cicd-webapp.git
```

Push:

```bash
git push -u origin main
```

Authenticate using a supported GitHub authentication method, such as Git Credential Manager or GitHub CLI. Do not put a personal access token in the remote URL or source code.

If `origin` already exists:

```bash
git remote -v
```

If it points to the wrong repository:

```bash
git remote set-url origin https://github.com/YOUR_GITHUB_USERNAME/devops-cicd-webapp.git
```

## 15.5 Verify GitHub

Refresh the GitHub repository page. Confirm that the files are visible.

---

# 16. Create Docker Hub repository and Jenkins credentials

## 16.1 Create Docker Hub repository

1. Open Docker Hub.
2. Sign in.
3. Create a repository named `devops-cicd-webapp`.
4. Record your Docker Hub username.
5. Select Public for the easiest first lab.

If you choose a private repository, configure Kubernetes image pull credentials before deployment.

## 16.2 Create a Docker Hub access token

1. Open Docker Hub account settings.
2. Find Personal access tokens.
3. Create a new token.
4. Give it the minimum permissions needed to push images.
5. Copy the token and keep it private.

Do not commit the token to GitHub.

## 16.3 Add Docker Hub credentials to Jenkins

Open Jenkins in your browser through the tunnel (configured in Section 17).

1. Go to **Manage Jenkins → Credentials**.
2. Select the appropriate global credential store.
3. Click **Add Credentials**.
4. Kind: **Username with password**.
5. Username: your Docker Hub username.
6. Password: your Docker Hub access token.
7. ID: `dockerhub-creds`.
8. Description: `Docker Hub push token`.
9. Save.

The Jenkinsfile will reference this credential ID. It will not contain the token.

---

# 17. Configure a secure route for GitHub webhooks to Jenkins

GitHub is hosted on the internet. Jenkins is on your EC2 server. We need a reachable HTTPS webhook endpoint.

For this beginner lab, use **Cloudflare Quick Tunnel**. It creates a temporary public HTTPS address and forwards requests to Jenkins on `localhost:8080`.

We will not open port 8080 in the EC2 security group.

> **Security warning:** Anyone who has the temporary Quick Tunnel URL can reach the Jenkins login page. Keep a strong Jenkins administrator password, do not share the URL, and stop the tunnel when not using it. Quick Tunnels are for testing and development, not production. For a long-running production Jenkins installation, use a properly configured, access-controlled tunnel or reverse proxy with HTTPS and authentication.

## 17.1 Install cloudflared on AWS Ubuntu

Run:

```bash
sudo mkdir -p --mode=0755 /usr/share/keyrings

curl -fsSL https://pkg.cloudflare.com/cloudflare-main.gpg \
  | sudo tee /usr/share/keyrings/cloudflare-main.gpg >/dev/null

echo 'deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared any main' \
  | sudo tee /etc/apt/sources.list.d/cloudflared.list

sudo apt update
sudo apt install -y cloudflared
```

Verify:

```bash
cloudflared --version
```

## 17.2 Start the tunnel

Run on AWS Ubuntu:

```bash
cloudflared tunnel --url http://localhost:8080
```

Wait for output similar to:

```text
https://random-words.trycloudflare.com
```

Copy the exact URL shown in your terminal.

Keep the tunnel process running. If you stop it, the temporary URL stops working.

## 17.3 Open Jenkins

In your Windows browser, open the exact URL printed by Cloudflare:

```text
https://YOUR-EXACT-TUNNEL.trycloudflare.com
```

You should see the Jenkins setup or login page.

Complete first-time Jenkins setup if you have not already done it.

**Do not use a guessed tunnel URL. Use the exact one printed by your EC2 terminal.**

## 17.4 Why do we use Cloudflare Tunnel?

GitHub cannot call a private `localhost` address on your EC2 server. The tunnel gives GitHub a public HTTPS endpoint and forwards traffic to Jenkins.

You do not need to open inbound port 8080 in AWS. The tunnel connection is initiated from the EC2 server to Cloudflare.

---

# 18. Bootstrap the first Docker image

Before Kubernetes can run the application, the first image must exist in Docker Hub.

## 18.1 Build the initial image on AWS EC2

We will use the first image as the initial Deployment image. Jenkins will later build a new image for each Git commit.

The simplest beginner method is to let Jenkins build the initial image too, then deploy it. To do that, create the Jenkinsfile in the next section and run the first pipeline after creating the initial Deployment with a temporary Nginx image.

We will first create the Kubernetes resources using `nginx:alpine`, then Jenkins will replace it with the application image.

---

# 19. Create Kubernetes Deployment and Service

These files are maintained in your local GitHub project. For the first bootstrap, we will apply them on the EC2 server by creating the files there, or by using the Jenkins checkout later.

## 19.1 Create the namespace

On AWS Ubuntu:

```bash
sudo kubectl create namespace devops-demo
```

If it already exists, continue.

## 19.2 Create a starter Deployment

On AWS Ubuntu:

```bash
cat > ~/webapp-deployment.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
  namespace: devops-demo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
        - name: nginx
          image: nginx:alpine
          ports:
            - containerPort: 80
EOF
```

Apply:

```bash
sudo kubectl apply -f ~/webapp-deployment.yaml
```

## 19.3 Create the Service

On AWS Ubuntu:

```bash
cat > ~/webapp-service.yaml <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: webapp-service
  namespace: devops-demo
spec:
  type: NodePort
  selector:
    app: webapp
  ports:
    - name: http
      port: 80
      targetPort: 80
      nodePort: 30080
EOF
```

Apply:

```bash
sudo kubectl apply -f ~/webapp-service.yaml
```

## 19.4 Verify the starter Deployment

```bash
sudo kubectl get all -n devops-demo
sudo kubectl rollout status deployment/webapp -n devops-demo
sudo kubectl get service webapp-service -n devops-demo
```

The Pod should become Ready.

## 19.5 Test the starter application

Open:

```text
http://YOUR_EC2_PUBLIC_IP:30080
```

You should see the default Nginx welcome page.

If it does not open:
- Confirm EC2 security group has inbound TCP `30080` from your current public IP.
- Check the K3s NodePort Service.
- Check the Pod status.
- Check that the public IP is correct.

Commands:

```bash
sudo kubectl get pods -n devops-demo
sudo kubectl describe service webapp-service -n devops-demo
sudo kubectl get endpoints webapp-service -n devops-demo
```

---

# 20. Create Kubernetes manifest files in your local project

Now create these two files in your local VS Code project. They will be committed to GitHub.

## 20.1 `deployment.yaml`

Use your Docker Hub username in the image path. The starter image is only temporary; Jenkins will replace it with the commit-specific application image.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
  namespace: devops-demo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
        - name: nginx
          image: nginx:alpine
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 80
```

## 20.2 `service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: webapp-service
  namespace: devops-demo
spec:
  type: NodePort
  selector:
    app: webapp
  ports:
    - name: http
      port: 80
      targetPort: 80
      nodePort: 30080
```

**Important:** The Deployment name, container name and namespace must match the Jenkinsfile:
- Deployment: `webapp`
- Container: `nginx`
- Namespace: `devops-demo`

---

# 21. Create the Jenkinsfile

Create a file named exactly:

```text
Jenkinsfile
```

It must be in the root of the GitHub repository.

Replace `YOUR_DOCKERHUB_USERNAME` with your actual Docker Hub username.

```groovy
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        IMAGE_REPO = 'YOUR_DOCKERHUB_USERNAME/devops-cicd-webapp'
        DOCKERHUB_CREDENTIALS = 'dockerhub-creds'
        K8S_NAMESPACE = 'devops-demo'
        K8S_DEPLOYMENT = 'webapp'
        K8S_CONTAINER = 'nginx'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm

                script {
                    env.IMAGE_TAG = sh(
                        script: 'git rev-parse --short=12 HEAD',
                        returnStdout: true
                    ).trim()

                    env.FULL_IMAGE = "${env.IMAGE_REPO}:${env.IMAGE_TAG}"
                }
            }
        }

        stage('Validate Source') {
            steps {
                sh '''
                    set -eu
                    test -f index.html
                    test -f style.css
                    test -f script.js
                    test -f Dockerfile
                    echo "Application files validated."
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    set -eu
                    docker build --pull -t "$FULL_IMAGE" .
                '''
            }
        }

        stage('Push Image to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: "${DOCKERHUB_CREDENTIALS}",
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x
                        echo "$DOCKERHUB_TOKEN" | docker login \
                          --username "$DOCKERHUB_USER" --password-stdin

                        docker push "$FULL_IMAGE"

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                    set -eu

                    kubectl apply -f deployment.yaml
                    kubectl apply -f service.yaml

                    kubectl set image \
                      deployment/"$K8S_DEPLOYMENT" \
                      "$K8S_CONTAINER"="$FULL_IMAGE" \
                      -n "$K8S_NAMESPACE"

                    kubectl rollout status \
                      deployment/"$K8S_DEPLOYMENT" \
                      -n "$K8S_NAMESPACE" \
                      --timeout=180s

                    kubectl get pods -n "$K8S_NAMESPACE"
                    kubectl get service webapp-service -n "$K8S_NAMESPACE"
                '''
            }
        }
    }

    post {
        success {
            echo 'AWS CI/CD pipeline completed successfully.'
        }

        failure {
            echo 'Pipeline failed. Check Console Output and the failed stage.'
        }
    }
}
```

## 21.1 Pipeline stage explanation

| Stage | What Jenkins does |
|---|---|
| Checkout | Downloads source code from GitHub |
| Validate Source | Checks the required files |
| Build Docker Image | Builds an image from Dockerfile |
| Push Image | Authenticates and pushes image to Docker Hub |
| Deploy to Kubernetes | Applies manifests, updates the Deployment image and waits for rollout |

The image tag uses the Git commit ID. This helps identify exactly which source-code revision is running.

---

# 22. Push Jenkinsfile and Kubernetes files to GitHub

On your Windows computer, in the VS Code terminal:

```bash
git add .
git status
git commit -m "Add Jenkins pipeline and Kubernetes manifests"
git push origin main
```

Refresh GitHub and verify:
- `Jenkinsfile`
- `deployment.yaml`
- `service.yaml`
- `Dockerfile`
- `index.html`
- `style.css`
- `script.js`

are all present.

---

# 23. Create the Jenkins Pipeline job

Open the Jenkins URL from the Cloudflare tunnel.

## 23.1 Create a new Pipeline job

1. Click **New Item**.
2. Enter name: `devops-cicd-webapp-pipeline`.
3. Select **Pipeline**.
4. Click **OK**.

## 23.2 Configure Pipeline from SCM

Scroll to the Pipeline section.

Set:

| Field | Value |
|---|---|
| Definition | Pipeline script from SCM |
| SCM | Git |
| Repository URL | `https://github.com/YOUR_GITHUB_USERNAME/devops-cicd-webapp.git` |
| Credentials | None for a public repository; use a read-only GitHub credential for a private repository |
| Branch Specifier | `*/main` |
| Script Path | `Jenkinsfile` |

Click **Save**.

## 23.3 Configure the GitHub trigger

Open the job → **Configure** → **Build Triggers**.

Select:

```text
GitHub hook trigger for GITScm polling
```

Save the job.

If the trigger is missing, verify the GitHub plugin is installed.

---

# 24. Run the first Jenkins pipeline manually

Before enabling automatic webhook deployment, test the pipeline.

1. Open the Jenkins job.
2. Click **Build Now**.
3. Open the build number.
4. Click **Console Output**.
5. Watch each stage.

Expected stages:

```text
Checkout
Validate Source
Build Docker Image
Push Image to Docker Hub
Deploy to Kubernetes
Finished: SUCCESS
```

The first successful run should:
- Download the GitHub project.
- Build the Docker image.
- Push the image to Docker Hub.
- Apply the Kubernetes manifests.
- Update the Kubernetes Deployment.
- Wait for the new Pod to become Ready.

If it fails, do not configure the webhook until you fix the failed stage.

---

# 25. Configure GitHub webhook

## 25.1 Copy the exact Cloudflare tunnel URL

The Cloudflare tunnel terminal prints a URL like:

```text
https://random-words.trycloudflare.com
```

Use the exact URL from your EC2 terminal. Do not reuse an old tunnel URL after restarting the tunnel.

## 25.2 Open GitHub webhook settings

1. Open your GitHub repository.
2. Click **Settings**.
3. Select **Webhooks**.
4. Click **Add webhook**.

## 25.3 Enter webhook details

Payload URL:

```text
https://YOUR-EXACT-TUNNEL.trycloudflare.com/github-webhook/
```

Replace the example hostname with the exact Cloudflare URL.

Other settings:

| Field | Value |
|---|---|
| Content type | `application/json` |
| Secret | Leave blank for this basic lab; for a hardened setup configure a webhook secret supported by your integration |
| Which events? | Just the push event |
| Active | Enabled |

Click **Add webhook**.

## 25.4 Test webhook delivery

Open the webhook you created and check **Recent Deliveries**.

A successful delivery should show a successful HTTP response.

If it fails:
- Confirm the Cloudflare tunnel process is running.
- Confirm the URL is correct.
- Confirm `/github-webhook/` is included.
- Confirm Jenkins is running.
- Confirm the Jenkins job trigger is enabled.
- Check the Jenkins and Cloudflare logs.

**Do not open EC2 port 8080 to the world as a quick fix.**

---

# 26. Complete end-to-end test

This is the main practical demonstration.

## 26.1 Change the website in VS Code

Open `index.html`.

Change:

```html
<h2 id="version">Version 1</h2>
```

to:

```html
<h2 id="version">Version 2 - AWS CI/CD Deployment Successful</h2>
```

Save the file.

## 26.2 Push the change to GitHub

In VS Code terminal:

```bash
git add index.html
git commit -m "Update website to version 2"
git push origin main
```

## 26.3 GitHub sends the webhook

GitHub sends a push event to:

```text
https://YOUR-EXACT-TUNNEL.trycloudflare.com/github-webhook/
```

## 26.4 Jenkins automatically starts

Open Jenkins in your browser.

You should see a new build starting automatically.

Open the build → **Console Output**.

Observe:
1. Checkout.
2. Validate Source.
3. Build Docker Image.
4. Push Image to Docker Hub.
5. Deploy to Kubernetes.

## 26.5 Kubernetes updates the application

Jenkins runs:

```bash
kubectl set image deployment/webapp nginx=YOUR_DOCKERHUB_USERNAME/devops-cicd-webapp:COMMIT_ID -n devops-demo
```

Kubernetes creates a new ReplicaSet/Pod using the new image and replaces the previous Pod.

## 26.6 Verify the application

Open in your browser:

```text
http://YOUR_EC2_PUBLIC_IP:30080
```

Refresh the page.

Expected:

```text
Version 2 - AWS CI/CD Deployment Successful
```

**Success condition:** You changed the code on your computer, pushed to GitHub, GitHub triggered Jenkins, Jenkins built and pushed a Docker image, Kubernetes updated the Deployment on AWS, and the browser showed the new version.

---

# 27. Useful monitoring commands

Run these commands in the AWS Ubuntu SSH terminal.

## 27.1 Check EC2 operating system and resources

```bash
hostname
free -h
df -h
uptime
top
```

Press `q` to exit `top`.

## 27.2 Check Jenkins

```bash
sudo systemctl status jenkins
sudo journalctl -u jenkins -f
```

## 27.3 Check Docker

```bash
sudo docker ps
sudo docker images
sudo docker system df
```

## 27.4 Check K3s

```bash
sudo systemctl status k3s
sudo kubectl get nodes
sudo kubectl get pods -A
```

## 27.5 Check application resources

```bash
sudo kubectl get all -n devops-demo
sudo kubectl get pods -n devops-demo -o wide
sudo kubectl get deployment webapp -n devops-demo
sudo kubectl get service webapp-service -n devops-demo
```

## 27.6 Check application logs

```bash
sudo kubectl logs deployment/webapp -n devops-demo
```

## 27.7 Check the deployed image

```bash
sudo kubectl get deployment webapp -n devops-demo \
  -o jsonpath='{.spec.template.spec.containers[0].image}'
```

## 27.8 Check Kubernetes events

```bash
sudo kubectl get events -n devops-demo --sort-by=.metadata.creationTimestamp
```

---

# 28. Rollback to the previous version

If the new release is faulty, Kubernetes can roll back to the previous Deployment revision if it is still available.

Run:

```bash
sudo kubectl rollout history deployment/webapp -n devops-demo
```

Rollback:

```bash
sudo kubectl rollout undo deployment/webapp -n devops-demo
```

Wait:

```bash
sudo kubectl rollout status deployment/webapp -n devops-demo
```

Check:

```bash
sudo kubectl get pods -n devops-demo
```

Refresh the application:

```text
http://YOUR_EC2_PUBLIC_IP:30080
```

Keep older Docker image tags in Docker Hub until they are no longer needed for rollback.

---

# 29. Troubleshooting

## A. SSH connection timed out

Check:
- EC2 instance is Running.
- Status checks are 2/2.
- Public IPv4 address is correct.
- Security group allows TCP 22 from your current public IP.
- Your `.pem` key matches the EC2 key pair.
- The username is `ubuntu`.

If your internet provider changes your public IP, update the SSH security-group source to your new My IP.

## B. Permission denied (publickey)

Check:
- Correct `.pem` file.
- Correct EC2 public IP.
- Correct username `ubuntu`.
- Correct file permissions.
- Correct AMI and key pair association.

## C. Jenkins page does not open through Cloudflare

On EC2:

```bash
sudo systemctl status jenkins
curl -I http://localhost:8080
```

Check:
- Jenkins is running.
- Cloudflare tunnel is running.
- You copied the exact current tunnel URL.
- You did not stop the tunnel terminal.

## D. Docker command not found

```bash
docker --version
which docker
sudo systemctl status docker
```

Install or repair Docker Engine using Section 7.

## E. Docker permission denied

```bash
getent group docker
id jenkins
ls -l /var/run/docker.sock
sudo -u jenkins -H docker info
```

Confirm Jenkins belongs to the actual Docker socket group and restart Jenkins after group changes.

## F. K3s node is NotReady

```bash
sudo systemctl status k3s
sudo journalctl -u k3s -n 100 --no-pager
sudo kubectl get nodes
sudo kubectl get pods -A
```

Check CPU, RAM, disk and K3s logs.

## G. Jenkins cannot run kubectl

```bash
sudo -u jenkins -H kubectl get nodes
sudo -u jenkins -H kubectl config current-context
sudo ls -l /var/lib/jenkins/.kube/config
```

Check kubeconfig ownership and permissions. Verify K3s is running.

## H. `ImagePullBackOff`

```bash
sudo kubectl get pods -n devops-demo
sudo kubectl describe pods -n devops-demo
```

Check:
- Docker Hub repository name.
- Image tag.
- Repository visibility.
- Whether Jenkins successfully pushed the image.
- Kubernetes pull credentials if the repository is private.

## I. Jenkins pipeline says Docker command not found

```bash
which docker
sudo -u jenkins -H sh -c 'command -v docker'
```

Check Jenkins service PATH and Docker installation.

## J. GitHub push does not trigger Jenkins

Check:
- The current Cloudflare tunnel URL is used.
- URL ends in `/github-webhook/`.
- Cloudflare tunnel is running.
- GitHub Recent Deliveries shows a successful response.
- Jenkins job has GitHub hook trigger enabled.
- Jenkins job is configured for the correct repository and `main` branch.

## K. Application page does not open

Check the AWS security group:
- Inbound TCP 30080 is allowed from your current public IP.

Check Kubernetes:

```bash
sudo kubectl get pods -n devops-demo
sudo kubectl get service webapp-service -n devops-demo
sudo kubectl get endpoints webapp-service -n devops-demo
```

Check that the Service selector matches Pod labels.

## L. Website still shows the old version

```bash
sudo kubectl get deployment webapp -n devops-demo -o wide
sudo kubectl rollout status deployment/webapp -n devops-demo
sudo kubectl get pods -n devops-demo
```

Check that Jenkins pushed a new commit-specific image and updated the Deployment. Refresh the browser.

## M. Disk space is full

```bash
df -h
docker system df
sudo journalctl --disk-usage
```

Do not blindly run `docker system prune -a` on a server where you need old images for rollback. Review unused images and containers before deleting them.

---

# 30. AWS server cost management and shutdown

This is very important because your EC2 server can continue generating charges.

## 30.1 When you finish for the day

You can stop the EC2 instance from the AWS Console:

1. Open EC2 → Instances.
2. Select `devops-cicd-server`.
3. Choose **Instance state → Stop instance**.
4. Confirm.

Stopping the instance generally stops its compute usage charges, but EBS storage and some other resources can continue to incur charges. Public IPv4 charges may also apply according to current AWS pricing.

When you start the instance again:
1. Select it in EC2.
2. Choose **Instance state → Start instance**.
3. Wait for Running and 2/2 checks.
4. Check its new Public IPv4 address.
5. Reconnect with SSH using the new IP.
6. Restart or verify Jenkins and K3s:

```bash
sudo systemctl status jenkins
sudo systemctl status k3s
```

7. Start a new Cloudflare Quick Tunnel.
8. If the tunnel hostname changes, update the GitHub webhook.

The EC2 public IPv4 address can change after stop/start unless you use an Elastic IP. Elastic IP and public IPv4 pricing must be checked before using them.

## 30.2 When you no longer need the lab

If you have finished the project and do not need the server:
1. Back up any files or Jenkins configuration you need.
2. Open EC2 → Instances.
3. Select the lab instance.
4. Choose **Instance state → Terminate instance**.
5. Confirm termination.
6. Review EBS volumes, snapshots, Elastic IPs and other resources separately to make sure unused resources are not left behind.

**Stopping is not the same as terminating.** Termination deletes the instance and may delete its root EBS volume if Delete on termination is enabled. Back up first.

---

# 31. Student completion checklist

## AWS setup

- [ ] Created AWS cost budget alert.
- [ ] Selected Mumbai region.
- [ ] Created Ubuntu Server 24.04 EC2 instance.
- [ ] Selected suitable instance type.
- [ ] Created and downloaded `.pem` key pair.
- [ ] Created dedicated security group.
- [ ] Restricted SSH to My IP.
- [ ] Opened application port 30080 only as required.
- [ ] Connected using SSH from Windows.
- [ ] Verified Ubuntu and system resources.

## Server installation

- [ ] Updated Ubuntu.
- [ ] Installed Docker Engine.
- [ ] Tested Docker with hello-world.
- [ ] Installed Java 21.
- [ ] Installed Jenkins LTS.
- [ ] Opened Jenkins and completed initial setup.
- [ ] Installed required Jenkins plugins.
- [ ] Installed K3s.
- [ ] Verified Kubernetes node is Ready.
- [ ] Created `devops-demo` namespace.
- [ ] Configured Jenkins Docker access.
- [ ] Configured Jenkins Kubernetes access.

## Application and GitHub

- [ ] Created HTML/CSS/JS application in VS Code.
- [ ] Created Dockerfile.
- [ ] Created GitHub repository.
- [ ] Pushed source code to GitHub.
- [ ] Created Docker Hub repository.
- [ ] Created Docker Hub access token.
- [ ] Added Docker Hub credentials to Jenkins.

## Kubernetes and Jenkins pipeline

- [ ] Created starter Kubernetes Deployment.
- [ ] Created NodePort Service.
- [ ] Verified Nginx at EC2 public IP port 30080.
- [ ] Created `deployment.yaml`.
- [ ] Created `service.yaml`.
- [ ] Created Jenkinsfile.
- [ ] Created Jenkins Pipeline job.
- [ ] Ran the first build manually.
- [ ] Confirmed Docker image push.
- [ ] Confirmed Kubernetes rollout.

## Webhook and final test

- [ ] Installed cloudflared.
- [ ] Started Cloudflare Quick Tunnel.
- [ ] Opened Jenkins through the tunnel.
- [ ] Enabled Jenkins GitHub hook trigger.
- [ ] Added GitHub webhook.
- [ ] Verified webhook delivery.
- [ ] Changed application code in VS Code.
- [ ] Pushed a new commit.
- [ ] Observed Jenkins start automatically.
- [ ] Verified Kubernetes deployed the new image.
- [ ] Opened the updated application in browser.
- [ ] Practised rollback.
- [ ] Stopped EC2 when finished.

---

# 32. Interview questions

1. What is AWS EC2?
2. What is an AMI?
3. What is an EC2 key pair?
4. What is a Security Group?
5. Why should SSH be restricted to My IP?
6. What is Jenkins?
7. What is a Jenkins Pipeline?
8. What is a GitHub webhook?
9. Why do we need a tunnel for GitHub to reach Jenkins?
10. What is Docker Engine?
11. What is a Docker image?
12. What is Docker Hub?
13. What is Kubernetes?
14. What is K3s?
15. Why does K3s use containerd?
16. What is a Pod?
17. What is a Deployment?
18. What is a Service?
19. What is NodePort?
20. What is a Kubernetes namespace?
21. Why does Jenkins need kubeconfig?
22. Why should Docker Hub tokens be stored in Jenkins Credentials?
23. Why use a Git commit ID as an image tag?
24. What is ImagePullBackOff?
25. How do you roll back a Kubernetes Deployment?
26. What is the difference between stopping and terminating an EC2 instance?
27. Why should port 6443 not be exposed publicly?
28. What are the security risks of giving Jenkins access to the Docker socket?

---

# 33. Final workflow

After the initial AWS server creation and software installation, the normal developer workflow is:

```text
LOCAL WINDOWS COMPUTER
        |
        v
Edit code in VS Code
        |
        v
git add .
        |
        v
git commit -m "Update application"
        |
        v
git push origin main
        |
        v
GITHUB REPOSITORY
        |
        v
GITHUB WEBHOOK
        |
        v
CLOUDFLARE TUNNEL
        |
        v
JENKINS ON AWS UBUNTU EC2
        |
        v
Docker build
        |
        v
Docker push to Docker Hub
        |
        v
kubectl updates Kubernetes Deployment
        |
        v
K3s pulls new image from Docker Hub
        |
        v
New Pod becomes Ready
        |
        v
http://EC2_PUBLIC_IP:30080
```

**Final result:** You create a new AWS Ubuntu EC2 server, install Jenkins, Docker and Kubernetes, and configure GitHub webhooks. After that, every code push from your local VS Code project can automatically build and deploy the application to Kubernetes on your AWS server.

---

# 34. Official documentation references

Use these official references if a package command or AWS Console label changes.

- AWS EC2 launch wizard: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-launch-instance-wizard.html
- AWS EC2 security groups: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/creating-security-group.html
- AWS EC2 SSH connection: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html
- Docker Engine on Ubuntu: https://docs.docker.com/engine/install/ubuntu/
- Jenkins Linux installation: https://www.jenkins.io/doc/book/installing/linux/
- Jenkins Java support: https://www.jenkins.io/doc/administration/requirements/java/
- K3s quick start: https://docs.k3s.io/quick-start
- K3s requirements: https://docs.k3s.io/installation/requirements
- Cloudflare Quick Tunnels: https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/

