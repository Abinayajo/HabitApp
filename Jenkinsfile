
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out HabitApp'
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                echo 'Building Spring Boot application'
                sh 'mvn -B clean verify'
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker image'
                sh 'docker build -t habit-tracker:${BUILD_NUMBER} .'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying HabitApp container'
                sh '''
                    docker rm -f habit-tracker-cd || true

                    docker run -d \
                      --name habit-tracker-cd \
                      --restart unless-stopped \
                      -p 8082:8080 \
                      habit-tracker:${BUILD_NUMBER}
                '''
            }
        }

        stage('Health Check') {
            steps {
                sh '''
                    for i in $(seq 1 20); do
                        if curl -fsS http://localhost:8082/api/habits; then
                            echo "HabitApp deployment successful"
                            exit 0
                        fi
                        sleep 3
                    done

                    docker logs habit-tracker-cd
                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo 'HabitApp CI/CD Pipeline Successful!'
        }
        failure {
            echo 'HabitApp CI/CD Pipeline Failed!'
        }
    }
}
