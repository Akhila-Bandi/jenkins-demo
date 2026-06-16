pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading code'
            }
        }

        stage('Build') {
            steps {
                bat 'echo Building Application'
            }
        }

        stage('Test') {
            steps {
                bat 'echo Running Tests'
            }
        }

        stage('Deploy') {
            steps {
                bat 'echo Deploying Application'
            }
        }
    }
}
