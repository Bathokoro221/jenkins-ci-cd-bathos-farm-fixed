# Bathos Farm - Jenkins CI/CD Pipeline

Bathos Farm Jenkins CI/CD pipeline with Docker.

This project builds, tests, builds a Docker image, pushes it to Docker Hub, and archives a build artifact.

## Repository files

- `Jenkinsfile` - Jenkins declarative pipeline
- `Dockerfile` - Docker image for Bathos Farm app
- `README.md` - This documentation

## Pipeline stages

1. **Checkout** - Checkout source code from 【entity-GitHub¦canonical_name=GitHub】
2. **Build** - List files and check Python version
3. **Test** - Check Dockerfile and Jenkinsfile exist, try to compile `app.py` if present
4. **Docker Build** - Build Docker image `bathokoro221/bathos-farm-app:BUILD_NUMBER`
5. **Docker Push** - Push image with `BUILD_NUMBER` tag and `latest` tag to Docker Hub
6. **Archive Artifact** - Create `bathos-farm-app-BUILD_NUMBER.tar.gz` and archive it in Jenkins

## Trigger Configuration

The pipeline uses polling trigger:

```groovy
triggers {
    pollSCM('H/5 * * * *')
}## Pipeline stages

1. **Checkout** - Checkout source code from GitHub
2. **Build** - List files and check Python version
3. **Test** - Check Dockerfile and Jenkinsfile exist, try to compile `app.py` if present
4. **Docker Build** - Build Docker image `bathokoro221/bathos-farm-app:BUILD_NUMBER`
5. **Docker Push** - Push image with `BUILD_NUMBER` tag and `latest` tag to Docker Hub
6. **Archive Artifact** - Create `bathos-farm-app-BUILD_NUMBER.tar.gz` and archive it in Jenkins

## Trigger Configuration

The pipeline uses polling trigger:
## Pipeline stages

1. **Checkout** - Checkout source code from GitHub
2. **Build** - List files and check Python version
3. **Test** - Check Dockerfile and Jenkinsfile exist, try to compile `app.py` if present
4. **Docker Build** - Build Docker image `bathokoro221/bathos-farm-app:BUILD_NUMBER`
5. **Docker Push** - Push image with `BUILD_NUMBER` tag and `latest` tag to Docker Hub
6. **Archive Artifact** - Create `bathos-farm-app-BUILD_NUMBER.tar.gz` and archive it in Jenkins

## Trigger Configuration

The pipeline uses polling trigger:
```
triggers {
    pollSCM('H/5 * * * *')
}
```

This checks GitHub every 5 minutes for new commits. Jenkins can also be triggered manually with **Build Now**, or by a GitHub webhook to Jenkins.

## Docker

Build locally:

```
docker build -t bathokoro221/bathos-farm-app:latest .
docker run -p 3000:3000 bathokoro221/bathos-farm-app:latest
```

Then open `http://localhost:3000`

Dockerfile:

```
FROM python:3-alpine
WORKDIR /app
COPY . .
EXPOSE 3000
CMD ["python", "-m", "http.server", "3000"]
```

## Credentials / Security

No passwords, tokens, or secrets are stored in this repo, in the Jenkinsfile, or in the Dockerfile.

Docker Hub login in Jenkins uses Jenkins Credentials Manager:

- Credential ID: `dockerhub-credentials`
- Type: Username with password
- Used in Jenkinsfile only as an ID:

```
docker.withRegistry('https://index.docker.io/v1/', 'dockerhub-credentials')
```

Setup in Jenkins:
1. Jenkins > Manage Jenkins > Credentials
2. Add Username with password for Docker Hub
3. ID must be `dockerhub-credentials`

Never commit a real Docker Hub password to GitHub.

## Artifact Management

Each successful build creates:

```
bathos-farm-app-BUILD_NUMBER.tar.gz
```

It contains `Jenkinsfile`, `Dockerfile`, and `README.md`.

It is saved in Jenkins with:

```
archiveArtifacts artifacts: 'bathos-farm-app-*.tar.gz', fingerprint: true
```

Find it in Jenkins: Build > Build Artifacts.

## Jenkins Setup

1. Install Jenkins with Docker Pipeline plugin
2. Create a new Pipeline job
3. Pipeline > Definition: Pipeline script from SCM
4. SCM: Git
5. Repository URL: `https://github.com/Bathokoro221/jenkins-ci-cd-bathos-farm-fixed`
6. Branch: `main`
7. Script Path: `Jenkinsfile`
8. Add credential `dockerhub-credentials` in Jenkins Credentials
9. Save and click **Build Now**

## Project

Bathos Farm App - Jenkins CI/CD Pipeline for Darey.io
