pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/Lavanya-Devalla/devops-pipeline-assignment.git'
            }
        }

        stage('Build') {
            steps {
                sh 'npm install'
            }
        }

        stage('Test') {
            steps {
                sh 'npm test'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t devops-app .'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker run -d -p 3000:3000 devops-app'
            }
        }
    }
}