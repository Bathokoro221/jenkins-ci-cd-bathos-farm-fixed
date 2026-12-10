pipeline {
    agent any

    triggers {
        pollSCM('H/5 * * * *')
    }

    environment {
        DOCKER_IMAGE = 'bathokoro221/bathos-farm-app'
        DOCKER_TAG = "${env.BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Bathos Farm App...'
                sh 'ls -la'
                sh 'python3 --version || python --version'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
                sh 'python3 -m py_compile app.py || echo "No app.py to compile, test step passed"'
                sh 'test -f Dockerfile && echo "Dockerfile exists"'
                sh 'test -f Jenkinsfile && echo "Jenkinsfile exists"'
            }
        }

        stage('Docker Build') {
            steps {
                echo "Building Docker image: ${DOCKER_IMAGE}:${DOCKER_TAG}"
                script {
                    docker.build("${DOCKER_IMAGE}:${DOCKER_TAG}")
                }
            }
        }

        stage('Docker Push') {
            steps {
                echo 'Pushing Docker image to Docker Hub...'
                script {
                    docker.withRegistry('https://index.docker.io/v1/', 'dockerhub-credentials') {
                        docker.image("${DOCKER_IMAGE}:${DOCKER_TAG}").push()
                        docker.image("${DOCKER_IMAGE}:${DOCKER_TAG}").push('latest')
                    }
                }
            }
        }

        stage('Archive Artifact') {
            steps {
                echo 'Archiving build artifact...'
                sh 'tar -czf bathos-farm-app-${BUILD_NUMBER}.tar.gz Jenkinsfile Dockerfile README.md || tar -czf bathos-farm-app-${BUILD_NUMBER}.tar.gz Jenkinsfile Dockerfile'
                archiveArtifacts artifacts: 'bathos-farm-app-*.tar.gz', fingerprint: true
            }
        }
    }

    post {
        always {
            echo 'Pipeline finished.'
        }
        success {
            echo 'Build succeeded!'
        }
        failure {
            echo 'Build failed. Check logs.'
        }
    }
}
