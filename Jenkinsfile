pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out HabitApp source code'
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                echo 'Building Spring Boot application'
                sh 'mvn -B clean verify'
            }
        }

        stage('Archive Artifact') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar',
                                 fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'HabitApp CI Pipeline Successful!'
        }
        failure {
            echo 'HabitApp CI Pipeline Failed!'
        }
    }
}
