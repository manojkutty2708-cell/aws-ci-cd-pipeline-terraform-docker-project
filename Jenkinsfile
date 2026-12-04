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

        stage('Transfer Docker Image') {
            steps {
                sh '''
                    docker save my-nginx-app:latest | ssh -i /var/lib/jenkins/.ssh/app_server_key -o StrictHostKeyChecking=accept-new ec2-user@172.31.25.240 'docker load'
                '''
            }
        }

        stage('Remote Docker Deploy') {
            steps {
                sh '''
                    ssh -i /var/lib/jenkins/.ssh/app_server_key ec2-user@172.31.25.240 '
                        docker stop nginx-app || true
                        docker rm nginx-app || true
                        docker run -d --name nginx-app -p 80:80 my-nginx-app:latest
                    '
                '''
            }
        }
    }
}
