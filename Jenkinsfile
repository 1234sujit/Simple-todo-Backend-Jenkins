
pipeline {

    agent any

    environment {
        PROJECT_NAME = "todo-backend"
        DOCKER_IMAGE = "sujit91137/todo-backend"
        DOCKER_TAG = "${BUILD_NUMBER}"

        EC2_HOST = "13.203.230.54"
        EC2_USER = "ubuntu"

        DOCKER_CONTAINER = "todo-backend"
        APP_PORT = "8082:8080"
    }

    stages {

        // 1. Download source code from GitHub
        stage("Checkout") {

            steps {
                checkout scm

                echo "Checkout successful"
                echo "Testing from GitHub repository"
                echo "solving push issue"
            }
        }


        // 2. Run test cases
        stage("Test") {

            steps {
                sh '''
                    chmod +x ./mvnw
                    ./mvnw test
                '''
            }
        }


        // 3. Build Spring Boot application
        stage("Build") {

            steps {
                sh '''
                    ./mvnw clean package -DskipTests
                '''

                echo "Maven build successful"
            }
        }


        // 4. Build Docker image
        stage("Docker Build") {

            steps {
                sh '''
                    docker build \
                    -t ${DOCKER_IMAGE}:${DOCKER_TAG} .
                '''

                echo "Docker image created successfully"
            }
        }


        // 5. Push Docker image to Docker Hub
        stage("Docker Push") {

            steps {

                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USERNAME',
                        passwordVariable: 'DOCKERHUB_PASSWORD'
                    )
                ]) {

                    sh '''
                        set -e

                        echo "$DOCKERHUB_PASSWORD" | docker login \
                            -u "$DOCKERHUB_USERNAME" \
                            --password-stdin

                        trap 'docker logout || true' EXIT

                        docker push ${DOCKER_IMAGE}:${DOCKER_TAG}

                        echo "Docker image pushed successfully"

                        docker images

                        docker image rm ${DOCKER_IMAGE}:${DOCKER_TAG} || true
                    '''
                }
            }
        }


        // 6. Deploy application to AWS EC2
        stage("EC2 Deploy") {

            steps {

                sshagent(['ec2-instance-key']) {

                    sh '''
                        set -e

                        mkdir -p ~/.ssh
                        chmod 700 ~/.ssh

                        ssh-keyscan -H "$EC2_HOST" >> ~/.ssh/known_hosts

                        ssh "$EC2_USER@$EC2_HOST" "
                            docker pull '${DOCKER_IMAGE}:${DOCKER_TAG}' &&

                            (docker rm -f '${DOCKER_CONTAINER}' || true) &&

                            docker run -d \
                                --name '${DOCKER_CONTAINER}' \
                                -p '${APP_PORT}' \
                                --restart unless-stopped \
                                '${DOCKER_IMAGE}:${DOCKER_TAG}'

                            docker ps
                        "

                        echo "Deployment completed successfully"
                    '''
                }
            }
        }
    }


    // Execute after pipeline completion
    post {

        success {
            echo "Pipeline completed successfully!"
            echo "Application deployed to AWS EC2."
        }

        failure {
            echo "Pipeline failed. Please check Console Output."
        }

        always {
            echo "Jenkins pipeline execution finished."
        }
    }
}
