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
                apt install docker.io -y
                apt install docker.io docker-compose -y
                docker build -t $DOCKER_USER/ib-image services/internetbanking
                docker build -t $DOCKER_USER/mb-image services/mobilebanking
                docker build -t $DOCKER_USER/insurance-image services/insurance
                docker build -t $DOCKER_USER/loans-image services/loan
                '''
            }
        }

        stage('Push Images') {
            steps {
                sh '''
                docker login -u $DOCKER_USER -p $PASSWORD
                docker push $DOCKER_USER/ib-image
                docker push $DOCKER_USER/mb-image
                docker push $DOCKER_USER/insurance-image
                docker push $DOCKER_USER/loans-image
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

