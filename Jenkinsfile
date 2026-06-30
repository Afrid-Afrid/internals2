pipeline {
    agent any

    tools {
        nodejs 'NodeJS18'
    }

    triggers {
        cron('* * * * *')
    }

    stages {

        stage('Clone') {
            steps {
                git 'https://github.com/Afrid-Afrid/internals2.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Build') {
            steps {
                sh 'npm run build'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t react-app:v1 .'
            }
        }

        stage('Deploy Swarm') {
            steps {
                sh 'docker service rm react-service || true'
                sh 'docker service create --name react-service -p 3000:80 react-app:v1'
            }
        }
    }
}