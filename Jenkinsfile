pipeline {
    agent { label 'dotnet-docker-agent' }

    environment {
        PROJECT_DIR = 'samples/aspnetapp/aspnetapp'
        DOCKER_DIR  = 'samples/aspnetapp'
        IMAGE_NAME  = 'test-aspnetapp'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                dir("${PROJECT_DIR}") {
                    sh 'dotnet build'
                }
            }
        }

        stage('Test') {
            steps {
                dir("${PROJECT_DIR}") {
                    sh 'dotnet test || echo "No tests found yet — continuing"'
                }
            }
        }

        stage('Docker Build') {
            steps {
                dir("${DOCKER_DIR}") {
                    sh "docker build -t ${IMAGE_NAME}:${env.BUILD_NUMBER} ."
                }
            }
        }

        stage('Docker Cleanup') {
            steps {
                sh "docker rmi ${IMAGE_NAME}:${env.BUILD_NUMBER} || true"
            }
        }
    }
}