pipeline {
  agent any

  environment {
    IMAGE_NAME = 'python-print-app:latest'
    CONTAINER_NAME = 'python-print-app'
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build Docker Image') {
      steps {
        sh "docker build -t ${IMAGE_NAME} ."
      }
    }

    stage('Run Docker Container') {
      steps {
        sh "docker rm -f ${CONTAINER_NAME} || true"
        sh "docker run --name ${CONTAINER_NAME} ${IMAGE_NAME}"
      }
    }
  }
}
