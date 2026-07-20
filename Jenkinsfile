pipeline {
    agent any

    stages {
        stage('Clone') {
            steps {
                echo 'Source Code Ready'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t welcomeapp .'
            }
        }

        stage('Run Container') {
            steps {
                bat 'docker run -d -p 8080:80 --name welcome-container welcomeapp'
            }
        }
    }
}