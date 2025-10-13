# Jenkins-Maestry
This Repo is used for demonstrating how automation is done using jenkins

# 🚀 Jenkins to EC2 Deployment — Automated Pipeline Guide

## 🎯 Objective
Automate the deployment of code (e.g., `index.html`) pushed to GitHub using **Jenkins**, so that Jenkins automatically deploys it to an **EC2 instance** via SSH.

---

## 🧰 Requirements
1. **GitHub Repository**
   - Must contain your `index.html` and a `Jenkinsfile`.

2. **Allow SSH Access**
   - Jenkins EC2 must be able to SSH into the target EC2.
   - Allow this by:
     - Adding Jenkins EC2’s public IP to the target EC2’s security group (for public IP access), or
     - Allowing SSH from the same security group (for private IP access).

3. **Create Deployment Path**
   ```bash
   sudo mkdir -p /data/web/app1
   ```

4. **Docker as Jenkins Agent**
   - Jenkins builds will run inside a Docker container.
   - The Docker container needs SSH access to the target EC2.

5. **Docker Image for Jenkins Agent**
   - Build locally or host on Docker Hub/ECR.
   - Must include `ssh`, `git`, and `docker` tools.

---

## ⚙️ Step 1: Configure SSH Access

### On Jenkins EC2:
Generate SSH keys:
```bash
ssh-keygen -t rsa
```
This creates:
```
~/.ssh/id_rsa        → Private key
~/.ssh/id_rsa.pub    → Public key
```

### On Target EC2:
Copy Jenkins public key to authorized keys:
```bash
mkdir -p ~/.ssh
echo "<paste-jenkins-public-key>" >> ~/.ssh/authorized_keys
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

✅ Test SSH connection:
```bash
ssh -i ~/.ssh/id_rsa ec2-user@<target-private-ip>
```

---

## ⚙️ Step 2: Configure SSH Credentials in Jenkins
1. Navigate to: **Manage Jenkins → Credentials → System → Global credentials**
2. Click **Add Credentials**
3. Fill in the following:
   - **Kind:** SSH Username with private key
   - **Username:** `ec2-user`
   - **Private Key:** Paste contents of `~/.ssh/id_rsa`
   - **ID:** `ec2-ssh`

---

## ⚙️ Step 3: Install Jenkins Plugins
Install these plugins:
- **Docker Pipeline**
- **SSH Agent Plugin**

Enable and start Docker:
```bash
sudo systemctl enable docker
sudo systemctl start docker
```

---

## ⚙️ Step 4: Create the Dockerfile

Create a file named `Dockerfile` in your repo:

```dockerfile
# ci-ssh: minimal tools to scp/ssh from pipeline
FROM alpine:3.20
RUN apk add --no-cache openssh-client rsync bash coreutils
WORKDIR /workspace
```

Build the Docker image locally on Jenkins EC2:
```bash
sudo docker build -t ci-ssh:latest .
```

---

## ⚙️ Step 5: Jenkinsfile Configuration - Refer github repo



---

## ⚙️ Step 6: Create Pipeline from SCM in Jenkins

1. Open **Jenkins Dashboard → New Item**
2. Enter job name → Select **Pipeline**
3. Under **Pipeline Definition**, choose:
   - **Definition:** Pipeline script from SCM
   - **SCM:** Git
   - **Repository URL:** `https://github.com/<your-username>/<your-repo>.git`
   - **Branch:** `main`
   - **Script Path:** `Jenkinsfile`
4. Click **Save → Build Now**

---

## 🧩 Why Each Step Matters

| Step | Purpose |
|------|----------|
| Generate SSH key | Allows Jenkins to securely access target EC2 |
| Copy public key | Grants Jenkins access without password |
| Create `/data/web/app1` | Defines deployment directory |
| Add credentials | Stores private key securely in Jenkins |
| SSH Agent Plugin | Enables pipelines to use credentials |
| Docker agent | Runs builds in isolated containers |
| Private IP | Ensures secure SG-to-SG communication |
| SSH Keyscan | Prevents SSH authenticity prompts |
| SCP command | Transfers code to target EC2 |

---

## ✅ Final Output
When you push new code to GitHub:
- Jenkins detects the change
- The pipeline spins up a Docker container
- The container SSHs into target EC2
- The updated `index.html` is copied to `/data/web/app1`
- Deployment completes automatically 🚀

