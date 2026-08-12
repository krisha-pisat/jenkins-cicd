pipeline {
    agent any

    tools {
        nodejs "NodeJS"
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Pulling code from GitHub...'
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing dependencies...'
                bat 'npm install'
            }
        }

        stage('Build') {
            steps {
                echo 'Building React app...'
                bat 'npm run build'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
                bat 'npm test -- --watchAll=false --passWithNoTests'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying React app...'
                echo 'Deployment stage completed.'
            }
        }
    }

    post {
        success {
            echo 'React pipeline executed successfully!'
        }

        failure {
            echo 'React pipeline failed!'
        }
    }
}