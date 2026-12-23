
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        DOCKER_USER = 'kaysekoushick'
        REGISTRY = 'docker.io'
        STACK_NAME = 'bank'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out Banking Application source code...'

                git branch: 'main',
                    url: 'https://github.com/Selva24-tech/Jenkins-Docker-Swarm-CICD-Banking-App.git'
            }
        }

        stage('Validate Docker') {
            steps {
                sh '''
                    docker --version
                    docker compose version
                    docker info
                    docker node ls
                '''
            }
        }

        stage('Build Images') {
            steps {
                script {
                    def tag = "build-${BUILD_NUMBER}"

                    sh """
                        docker build -t ${DOCKER_USER}/ib-image:${tag} services/internetbanking
                        docker build -t ${DOCKER_USER}/mb-image:${tag} services/mobilebanking
                        docker build -t ${DOCKER_USER}/insurance-image:${tag} services/insurance
                        docker build -t ${DOCKER_USER}/loans-image:${tag} services/loan
                    """
                }
            }
        }

        stage('Login to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DH_USER',
                        passwordVariable: 'DH_PASSWORD'
                    )
                ]) {
                    sh '''
                        echo "$DH_PASSWORD" | docker login \
                            -u "$DH_USER" \
                            --password-stdin
                    '''
                }
            }
        }

        stage('Push Images') {
            steps {
                script {
                    def tag = "build-${BUILD_NUMBER}"

                    sh """
                        docker push ${DOCKER_USER}/ib-image:${tag}
                        docker push ${DOCKER_USER}/mb-image:${tag}
                        docker push ${DOCKER_USER}/insurance-image:${tag}
                        docker push ${DOCKER_USER}/loans-image:${tag}
                    """
                }
            }
        }

        stage('Deploy to Docker Swarm') {
            steps {
                script {
                    def tag = "build-${BUILD_NUMBER}"

                    withEnv(["IMAGE_TAG=${tag}"]) {
                        sh '''
                            export IB_IMAGE="$DOCKER_USER/ib-image:$IMAGE_TAG"
                            export MB_IMAGE="$DOCKER_USER/mb-image:$IMAGE_TAG"
                            export INSURANCE_IMAGE="$DOCKER_USER/insurance-image:$IMAGE_TAG"
                            export LOANS_IMAGE="$DOCKER_USER/loans-image:$IMAGE_TAG"

                            docker stack deploy \
                                --with-registry-auth \
                                -c docker-compose.yml \
                                "$STACK_NAME"
                        '''
                    }
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    echo "Checking Docker Swarm services..."

                    docker stack services "$STACK_NAME"

                    echo "Checking running containers..."

                    docker stack ps "$STACK_NAME"
                '''
            }
        }
    }

    post {
        success {
            echo 'Banking application deployed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Jenkins console output.'
        }

        always {
            sh 'docker logout || true'
            echo 'CI/CD pipeline execution completed.'
        }
    }
}

