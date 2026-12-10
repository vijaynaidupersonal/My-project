pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Pulling latest code from GitHub...'
            }
        }

        stage('Build') {
            steps {
                echo 'Building the project...'
                bat 'echo Hello from Windows Command Prompt!'
            }
        }

        stage('Test') {
            steps {
                echo 'Running automated tests...'
                bat 'dir'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deployment complete!'
            }
        }
    }
}
