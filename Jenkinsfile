pipeline {
    agent any

    stages {

      

        stage('Build Docker Image') {
            steps {
        withCredentials([usernamePassword(credentialsId: 'docker-hub-credentials', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
            bat 'echo %DOCKER_PASS% | docker login -u %DOCKER_USER% --password-stdin'
            bat 'docker build -t vite-app .'
        }
    }
        }

        stage('Deploy Container') {
            steps {
                bat '''
                docker stop vite-container || echo Container not running
                docker rm vite-container || echo Container not found
                docker run -d -p 8081:80 --name vite-container vite-app
                '''
            }
        }
    }
}
