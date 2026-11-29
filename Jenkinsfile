pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                dir('Starbucks') {
                    sh 'npm ci'
                }
            }
        }

        stage('Build React Application') {
            steps {
                dir('Starbucks') {
                    sh 'npm run build'
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t starbucks-clone:latest .'
            }
        }
    }

    post {
        success {
            echo 'Starbucks application build completed successfully.'
        }

        failure {
            echo 'Starbucks CI pipeline failed.'
        }
    }
}
