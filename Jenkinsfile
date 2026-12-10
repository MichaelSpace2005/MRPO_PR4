
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'wms-app'
        DOCKER_HOST = 'tcp://docker:2375'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Check Docker') {
            steps {
                retry(10) {
                    sh 'docker version'
                }
            }
        }

        stage('Build') {
            steps {
                sh '''
                    docker build \
                      -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Test') {
            steps {
                sh '''
                    docker run --rm \
                      ${IMAGE_NAME}:${BUILD_NUMBER} \
                      python -m pytest -q
                '''
            }
        }

        stage('Deploy to Staging') {
            steps {
                sh '''
                    docker rm -f wms-staging || true

                    docker run -d \
                      --name wms-staging \
                      -p 5001:5000 \
                      ${IMAGE_NAME}:${BUILD_NUMBER}
                '''
            }
        }

        stage('Staging Smoke Test') {
            steps {
                sh '''
                    docker run --rm \
                      --network container:wms-staging \
                      curlimages/curl:8.10.1 \
                      -fsS http://127.0.0.1:5000/health
                '''
            }
        }

        stage('Manual Approval') {
            steps {
                input message: 'Развернуть WMS в Production?',
                      ok: 'Deploy'
            }
        }

        stage('Deploy to Production') {
            steps {
                sh '''
                    docker rm -f wms-production || true

                    docker run -d \
                      --name wms-production \
                      -p 5002:5000 \
                      ${IMAGE_NAME}:${BUILD_NUMBER}
                '''
            }
        }
    }

    post {
        success {
            echo 'WMS CI/CD pipeline completed successfully!'
        }

        failure {
            echo 'WMS CI/CD pipeline failed!'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
