pipeline {
    agent any

    stages {

        stage('Clone Repo') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t flask-devops-app .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh 'docker stop flask-devops || true'
                sh 'docker rm flask-devops || true'
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker run -d -p 5000:5000 --name flask-devops flask-devops-app'
            }
        }
    }
}
