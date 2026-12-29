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

        stage('Build and Deploy') {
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
