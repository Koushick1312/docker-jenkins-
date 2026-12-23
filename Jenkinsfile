pipeline {
    agent any

    environment {
        DOCKER_USER = "kaysekoushick"
    }

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/Selva24-tech/Jenkins-Docker-Swarm-CICD-Banking-App.git'
            }
        }

        stage('Build Images') {
            steps {
                sh '''
                sudo apt install docker.io -y
                sudo apt install docker.io docker-compose -y
                docker build -t kaysekoushick/ib-image services/internetbanking
                docker build -t kaysekoushick/mb-image services/mobilebanking
                docker build -t kaysekoushick/insurance-image services/insurance
                docker build -t kaysekoushick/loans-image services/loan
                '''
            }
        }

        stage('Push Images') {
            steps {
                sh '''
                docker login -u kaysekoushick -p dckr_pat_ylZDE9tK0YsChLpxnTAw60d2YVQ
                docker push kaysekoushick/ib-image
                docker push kaysekoushick/mb-image
                docker push kaysekoushick/insurance-image
                docker push kaysekoushick/loans-image
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker stack deploy -c docker-compose.yml bank'
            }
        }
    }
}

