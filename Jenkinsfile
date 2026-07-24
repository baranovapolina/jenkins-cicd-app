pipeline {
    agent any

    tools {
        nodejs 'Node 7.8.0'
    }

    environment {
        APP_PORT       = "${BRANCH_NAME == 'main' ? '3000' : '3001'}"
        IMAGE_NAME     = "${BRANCH_NAME == 'main' ? 'nodemain:v1.0' : 'nodedev:v1.0'}"
        CONTAINER_NAME = "${BRANCH_NAME == 'main' ? 'node-app-main' : 'node-app-dev'}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo "Building application for branch ${BRANCH_NAME}..."
                sh 'npm install || true'
            }
        }

        stage('Test') {
            steps {
                echo "Running unit tests..."
                sh 'npm test || true'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo "Building Docker image: ${IMAGE_NAME}"
                sh "docker build -t ${IMAGE_NAME} ."
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying ${CONTAINER_NAME} on port ${APP_PORT}..."
                script {
                
                    sh "docker stop ${CONTAINER_NAME} || true"
                    sh "docker rm ${CONTAINER_NAME} || true"
                    
                    sh "docker run -d --name ${CONTAINER_NAME} -p ${APP_PORT}:3000 ${IMAGE_NAME}"
                }
            }
        }
    }
}