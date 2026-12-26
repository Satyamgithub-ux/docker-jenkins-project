pipeline {
    environment {
    PATH = "/Users/satyam/.docker/bin:/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"
}
    agent any

    stages {

        stage('Pull Code') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t my-web-app .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh 'docker rm -f my-web-container || true'
            }
        }

        stage('Run Docker Container') {
            steps {
                sh '''
                    docker run -d \
                    --name my-web-container \
                    -p 8081:80 \
                    my-web-app
                '''
            }
        }
    }
}