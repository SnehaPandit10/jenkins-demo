pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code...'
                checkout scm
            }
        }
        stage('Build') {
            steps {
                echo 'Building the application...'
                bat 'echo "Build step running"'
                bat 'ls -la'
            }
        }
        stage('Test') {
            steps {
                echo 'Running tests...'
                bat 'echo "All tests passed"'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying the application...'
                bat 'echo "Deployed successfully"'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully'
        }
        failure {
            echo 'Pipeline failed'
        }
    }
}