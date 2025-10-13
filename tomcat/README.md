# Jenkins Pipeline for Automated Tomcat WAR Deployment

## Overview
This pipeline automates the deployment of a Tomcat-based Java application (`gts.war`) onto an EC2 instance. The Jenkins job monitors a GitHub repository and, upon changes, copies the WAR file to the target Tomcat server, restarts Tomcat, and verifies application health.

---

## 1. Prerequisites

### On the EC2 (Target Instance)
- Tomcat 9.0.107 installed under `/app/tomcat`
- JDK 11 (OpenJDK) installed
- WAR deployment directory: `/app/tomcat/webapps/`
- Shutdown/startup scripts under `/app/tomcat/bin/`

```bash
/app/tomcat/bin/shutdown.sh
/app/tomcat/bin/startup.sh
```
- Allow `ec2-user` to execute these scripts without a password:
```bash
sudo visudo
# Add this line:
ec2-user ALL=(ALL) NOPASSWD: /app/tomcat/bin/shutdown.sh, /app/tomcat/bin/startup.sh
```

### On the Jenkins Server
- Jenkins running (Docker or native)
- SSH key added to Jenkins credentials (ID: `ec2-ssh`)
- Private key corresponds to public key in target EC2’s `~/.ssh/authorized_keys`
- Docker installed (if using Docker agent)

---

## 2. Directory Structure in GitHub

```
repo-root/
│
├── main/
│   └── tomcat/
│       └── gts.war
		Jenkinsfile
```

---

## 3. Docker Image for Jenkins Agent

Create a lightweight image for SSH-based deployments:

```dockerfile
FROM alpine:3.20
RUN apk add --no-cache openssh-client rsync bash coreutils curl
WORKDIR /workspace
CMD ["bash"]
```

Build and tag it:
```bash
docker build -t ci-ssh:1.0 .
```

---

## 4. Jenkinsfile Explained

Refer to github repo


## 5. Verification

After a successful run:
1. WAR file will be deployed at `/app/tomcat/webapps/gts.war`.
2. Tomcat will restart automatically.
3. The app should be accessible at `http://10.11.12.80:8080/gts/`.
4. Jenkins console log will show:  
   ✅ `Deployed gts.war and restarted Tomcat successfully.`

---

## 6. Optional Enhancements
- Replace shell scripts with `systemctl` if Tomcat runs as a system service.
- Integrate a rollback stage (restore last `.bak` file).


Miscallenous:

Donot use bash_profile for setting JAVA_HOME
Use setenv.sh file to set java_home because jenkins doesn't takes bash_profile so as to start/stop the tomcat instances.
