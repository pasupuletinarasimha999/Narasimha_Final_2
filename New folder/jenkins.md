# Jenkins Quick Reference

CI/CD automation server using Declarative/Scripted Pipelines (`Jenkinsfile`).

---

## 1. Agents & Connecting a Permanent Node

A Jenkins **agent** offloads builds from the controller (master).

1. **Manage Jenkins -> Nodes -> New Node** -> choose **Permanent Agent**.
2. Set **Remote root directory**, **Labels**, and launch method (**Launch agent by connecting it to the controller** / WebSocket).
3. Start the agent on the target host:

```bash
java -jar agent.jar \
  -url <JENKINS_URL> \
  -secret <SECRET_KEY> \
  -name <NODE_NAME> \
  -workDir "/var/lib/jenkins-agent"
```

### Pipeline `agent` Options

| Directive | Usage |
| :--- | :--- |
| `agent any` | Run on any available agent |
| `agent none` | No global agent; specify per `stage` |
| `agent { label 'linux' }` | Run on agent matching label |
| `agent { docker { image 'maven:3-alpine' args '-v /root/.m2:/root/.m2' } }` | Ephemeral Docker container |
| `agent { dockerfile { filename 'Dockerfile' dir 'docker' } }` | Build custom Dockerfile agent |
| `agent { node { label 'linux' customWorkspace '/custom/ws' } }` | Custom workspace path |

---

## 2. Parallel Stages, `options`, `lock`, `input`, & `post`

```groovy
pipeline {
    agent any

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        disableConcurrentBuilds()
        timeout(time: 30, unit: 'MINUTES')
    }

    parameters {
        string(name: 'DEPLOY_ENV', defaultValue: 'staging', description: 'Target environment')
        booleanParam(name: 'APPROVE_PROD', defaultValue: false, description: 'Approve prod deploy?')
    }

    triggers {
        cron('H 2 * * *')
    }

    stages {
        stage('Parallel Tests') {
            parallel {
                stage('Unit Tests') {
                    steps { echo 'Running Unit Tests' }
                }
                stage('Integration Tests') {
                    steps { echo 'Running Integration Tests' }
                }
            }
        }

        stage('Approval') {
            steps {
                script {
                    def ok = input(
                        id: 'Approval',
                        message: 'Deploy to production?',
                        parameters: [
                            [$class: 'BooleanParameterDefinition', defaultValue: true, description: 'Approve?', name: 'approve']
                        ]
                    )
                    if (!ok) {
                        error 'Deployment not approved'
                    }
                }
            }
        }

        stage('Deploy') {
            steps {
                lock(resource: 'deploy-lock') {
                    echo "Deploying to ${params.DEPLOY_ENV}..."
                }
            }
        }
    }

    post {
        always  { cleanWs() }
        success { echo 'Pipeline succeeded!' }
        failure { echo 'Pipeline failed!' }
    }
}
```

---

## 3. Credentials & Uploading to Azure Blob Storage

Manage secrets under **Manage Jenkins -> Credentials**. Authenticate via Service Principal (`azure-sp-client-id` / `azure-sp-secret`) or Managed Identity on Azure VM agents.

```groovy
pipeline {
    agent any
    environment {
        AZURE_CLIENT_ID       = credentials('azure-client-id')
        AZURE_CLIENT_SECRET   = credentials('azure-client-secret')
        AZURE_TENANT_ID       = credentials('azure-tenant-id')
    }
    stages {
        stage('Upload to Azure Blob Storage') {
            steps {
                sh '''
                  az login --service-principal -u "$AZURE_CLIENT_ID" -p "$AZURE_CLIENT_SECRET" --tenant "$AZURE_TENANT_ID"
                  az storage blob upload \
                    --account-name myjenkinsstorage \
                    --container-name builds \
                    --name my-app.jar \
                    --file target/my-app.jar \
                    --auth-mode login \
                    --overwrite
                '''
            }
        }
    }
}
```

For SSH/secret files in a single step:

```groovy
withCredentials([sshUserPrivateKey(credentialsId: 'ssh-key', keyFileVariable: 'KEY')]) {
    sh 'ssh -i "$KEY" user@host "uptime"'
}
```

---

## 4. Kubernetes Cloud & Dynamic Pod Agents

Configure under **Manage Jenkins -> Clouds -> New cloud -> Kubernetes** (requires Kubernetes plugin), or define inline YAML in the `Jenkinsfile`:

```groovy
pipeline {
    agent {
        kubernetes {
            yaml """
apiVersion: v1
kind: Pod
spec:
  containers:
    - name: maven
      image: maven:3.9-eclipse-temurin-17
      command: ['sleep']
      args: ['infinity']
      resources:
        requests: { cpu: '500m', memory: '512Mi' }
        limits:   { cpu: '1',    memory: '1024Mi' }
    - name: nodejs
      image: node:20-alpine
      command: ['sleep']
      args: ['infinity']
"""
        }
    }
    stages {
        stage('Build') {
            steps {
                container('maven') { sh 'mvn clean package' }
            }
        }
        stage('Test') {
            steps {
                container('nodejs') { sh 'npm ci && npm test' }
            }
        }
    }
}
```

---

## 5. Multibranch Pipelines & Shared Libraries

- **Multibranch Pipeline**: Automatically discovers branches/PRs containing a `Jenkinsfile` and creates per-branch jobs (**New Item -> Multibranch Pipeline -> Branch Sources -> Build Configuration -> Scan Triggers**).
- **Shared Libraries**: Centralize reusable Groovy steps across repos via **Manage Jenkins -> System -> Global Trusted Pipeline Libraries**:
  ```groovy
  @Library('my-shared-lib@main') _
  ```

---

## 6. Backup & `/var/lib/jenkins` Structure

Back up `JENKINS_HOME` (`/var/lib/jenkins`):

| Directory / File | Contents |
| :--- | :--- |
| `jobs/` | Job definitions (`config.xml`) and build history |
| `plugins/` | Installed `.jpi`/`.hpi` plugins |
| `config.xml`, `credentials.xml`, `secrets/` | Core Jenkins & encrypted credentials config |
| `userContent/` | Static files served by Jenkins |
| `workspace/` | Temporary build checkouts (usually excluded from backups) |
