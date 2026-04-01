pipeline {
    agent any

    environment {
        IMAGE_NAME = 'react-app-frontdev'
        REGISTRY = '192.168.1.28:5000'
        PROD_SERVER = '192.168.1.38'
        PROD_USER = 'deploy'
        CONTAINER_NAME = 'app-production'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install & Test') {
            agent {
                docker {
                    image 'node:20-alpine'
                    args '--entrypoint=""'
                    reuseNode true
                }
            }
            steps {
                sh 'npm install --cache .npm-cache'
                sh 'npm run test:run'
                sh 'npm run build'
            }
        }

        stage('Build y push imagen') {
            when { branch 'main' }
            steps {
                script {
                    sh "docker build -t ${REGISTRY}/${IMAGE_NAME}:${env.BUILD_NUMBER} ."
                    sh "docker tag ${REGISTRY}/${IMAGE_NAME}:${env.BUILD_NUMBER} ${REGISTRY}/${IMAGE_NAME}:latest"
                    sh "docker push ${REGISTRY}/${IMAGE_NAME}:${env.BUILD_NUMBER}"
                    sh "docker push ${REGISTRY}/${IMAGE_NAME}:latest"
                }
            }
        }

        stage('Deploy a produccion') {
            when { branch 'main' }
            steps {
                script {
                    sh """
                        ssh -i /var/lib/jenkins/.ssh/id_ed25519 \
                            -o StrictHostKeyChecking=no \
                            ${PROD_USER}@${PROD_SERVER} '
                                docker pull ${REGISTRY}/${IMAGE_NAME}:latest &&
                                docker stop ${CONTAINER_NAME} || true &&
                                docker rm ${CONTAINER_NAME} || true &&
                                docker run -d \
                                    --name ${CONTAINER_NAME} \
                                    --restart always \
                                    -p 80:80 \
                                    ${REGISTRY}/${IMAGE_NAME}:latest
                            '
                    """
                }
            }
        }
    }

    post {
        success {
            echo "Deploy exitoso — http://${PROD_SERVER}"
        }
        failure {
            echo "Pipeline fallido. Revisar logs."
        }
        always {
            cleanWs()
        }
    }
}
