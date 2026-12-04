pipeline {
    agent any

    stages {
        stage('GitHub Checkout') {
            steps {
                git branch: 'main',
                url: 'https://github.com/manojkutty2708-cell/aws-ci-cd-pipeline-terraform-docker-project.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Application code downloaded successfully'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t my-nginx-app:latest .'
            }
        }

        stage('Docker Deploy') {
            steps {
                sh '''
                    docker stop nginx-container || true
                    docker rm nginx-container || true
                    docker run -d --name nginx-container -p 80:80 my-nginx-app:latest
                '''
            }
        }
    }
}
