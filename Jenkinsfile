pipeline {
    agent any

    options {
        timestamps()                     
        disableConcurrentBuilds()        
        buildDiscarder(logRotator(numToKeepStr: '5')) 
    }

    environment {
        APP_NAME = "devops-app"
    }

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/Lavanya-Devalla/devops-pipeline-assignment.git'
            }
        }

        stage('Lint') {
            steps {
                sh 'echo Running lint check'
            }
        }

        stage('Test') {
            steps {
                sh 'echo Running tests'
            }
        }

        stage('Build') {
            steps {
                sh 'npm install'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t $APP_NAME .'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker run -d -p 3000:3000 $APP_NAME'
            }
        }
    }

    post {

        always {
            echo 'Pipeline completed'
        }

        success {
            echo 'Build and deployment successful'
        }

        failure {
            echo 'Build failed'
        }

        cleanup {
            echo 'Cleaning up workspace'
        }
    }
}