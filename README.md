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
}
