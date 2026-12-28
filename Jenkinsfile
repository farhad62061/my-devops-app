pipeline {
    agent any
    environment {
        IMAGE_NAME = "ahadad212@gmail.com/my-devops-app"
    }
    stages {
        stage('1. Checkout Code') {
            steps {
                git branch: 'main',
                    credentialsId: 'github',
                    url: 'https://github.com/ahadad212@gmail.com/my-devops-app.git'
            }
        }
        stage('2. Build Docker Image') {
            steps {
                sh "docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} -t ${IMAGE_NAME}:latest ."
            }
        }
        stage('3. Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                    sh 'echo $PASS | docker login -u $USER --password-stdin'
                    sh "docker push ${IMAGE_NAME}:${BUILD_NUMBER}"
                    sh "docker push ${IMAGE_NAME}:latest"
                }
            }
        }
        stage('4. Deploy Application') {
            steps {
                sh "docker rm -f my-web-app || true"
                sh "docker run -d --name my-web-app -p 8081:80 ${IMAGE_NAME}:latest"
            }
        }
    }
}
