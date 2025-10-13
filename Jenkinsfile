pipeline {
  agent {
    docker {
      image 'ci-ssh:latest'   // image has openssh-client + bash
      args '-u root'
      reuseNode false
    }
  }

  environment {
    REMOTE_HOST = 'ec2-3-110-213-204.ap-south-1.compute.amazonaws.com'  // 🖥️ Targeted EC2 instance
    REMOTE_USER = 'ec2-user'
    REMOTE_DIR  = '/data/web/secure/application1'
  }

  stages {
    stage('Checkout') {
      steps { checkout scm }
    }

    stage('Deploy to Targeted EC2') {
      steps {
        sshagent(credentials: ['ec2-ssh']) {
          sh '''
            set -e
            # prepare known_hosts so SSH is non-interactive
            mkdir -p ~/.ssh && chmod 700 ~/.ssh
            touch ~/.ssh/known_hosts && chmod 600 ~/.ssh/known_hosts
            ssh-keyscan -H "$REMOTE_HOST" >> ~/.ssh/known_hosts

            # ensure path & ownership (idempotent)
            ssh ${REMOTE_USER}@${REMOTE_HOST} "sudo mkdir -p ${REMOTE_DIR} && sudo chown -R ${REMOTE_USER}:${REMOTE_USER} ${REMOTE_DIR}"

            # optional backup
            ssh ${REMOTE_USER}@${REMOTE_HOST} "cp ${REMOTE_DIR}/index.html ${REMOTE_DIR}/index.html.bak.$(date +%s) 2>/dev/null || true"

            # upload and verify
            scp index.html ${REMOTE_USER}@${REMOTE_HOST}:${REMOTE_DIR}/index.html
            ssh ${REMOTE_USER}@${REMOTE_HOST} "ls -l ${REMOTE_DIR} && head -n 3 ${REMOTE_DIR}/index.html"
          '''
        }
      }
    }
  }

  post {
    success { echo "✅ Deployed to ${env.REMOTE_HOST}:${env.REMOTE_DIR}" }
    failure { echo "❌ Deployment failed. Check console logs." }
  }
}