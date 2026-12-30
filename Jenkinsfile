pipeline {
    agent any

    options {
        timestamps()
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                echo 'Source code checked out successfully.'
            }
        }

        stage('Build Docker Images') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'db-root-password',
                        variable: 'DB_ROOT_PASSWORD'
                    )
                ]) {
                    sh '''
                        set -e

                        echo "Building Docker images..."
                        docker compose -p devops-appgestiondesprojets build

                        echo "Docker images built successfully!"
                    '''
                }
            }
        }

        stage('Push Images to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USERNAME',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        set -e

                        trap 'docker logout >/dev/null 2>&1 || true' EXIT

                        echo "Logging in to Docker Hub..."
                        echo "$DOCKERHUB_TOKEN" | docker login \
                            -u "$DOCKERHUB_USERNAME" \
                            --password-stdin

                        echo "Tagging backend image..."
                        docker tag devops-backend:1.0 \
                            ribou1969/devops-backend:1.0

                        echo "Tagging frontend image..."
                        docker tag devops-frontend:1.0 \
                            ribou1969/devops-frontend:1.0

                        echo "Pushing backend image..."
                        docker push ribou1969/devops-backend:1.0

                        echo "Pushing frontend image..."
                        docker push ribou1969/devops-frontend:1.0

                        echo "Both images pushed successfully!"
                    '''
                }
            }
        }

        stage('Deploy Application') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'db-root-password',
                        variable: 'DB_ROOT_PASSWORD'
                    )
                ]) {
                    sh '''
                        set -e

                        echo "Deploying application..."
                        docker compose -p devops-appgestiondesprojets up -d --remove-orphans
                    '''
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    set -e

                    echo "Checking containers..."

                    docker inspect -f '{{.State.Running}}' devops-mysql | grep -q true
                    docker inspect -f '{{.State.Running}}' devops-backend | grep -q true
                    docker inspect -f '{{.State.Running}}' devops-frontend | grep -q true

                    echo "Checking MySQL health..."
                    docker inspect -f '{{.State.Health.Status}}' devops-mysql | grep -q healthy

                    echo "Checking frontend HTTP response..."
                    curl -fsS http://localhost:4200/ > /dev/null

                    echo "Deployment verified successfully!"
                    docker compose -p devops-appgestiondesprojets ps
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the stage logs.'
        }
    }
}
