pipeline{
agent any

environment{
    PROJECT_NAME="todo-backend"
    DOCKER_IMAGE="sujit91137/todo-backend"
    DOCKER_TAG="${BUILD_NUMBER}"
}
stages{
    stage("Commit stage"){
     steps{
        checkout scm
        echo "Checkout Successful"
        echo "Welcome to the Jenkins Pipeline"
     }
    }
    stage("Welcome stage"){
        steps{
            echo "Welcome to the Jenkins Pipeline"
            echo "Project Name: ${PROJECT_NAME}"
            echo "Build Number: ${BUILD_NUMBER}"
            echo "Docker Image: ${DOCKER_IMAGE}"
            echo "Docker Tag: ${DOCKER_TAG}"
        }
    }
}

}