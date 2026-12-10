
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5001"
        IMAGE_NAME = "ved-app"
        PATH = "C:\\Program Files\\Docker\\Docker\\resources\\bin;${env.PATH}"
    }

    stages {
        stage('1. Application Build & Test') {
            steps {
                bat '"C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" app.py'
            }
        }

        stage('2. Build & Tag Docker Image') {
            steps {
                bat '"C:\\Users\\STUDENT\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" build -t localhost:5001/ved-app:%BUILD_NUMBER% -t localhost:5001/ved-app:latest .'
            }
        }

        stage('3. Push Image to Registry') {
            steps {
                bat '"C:\\Users\\STUDENT\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" push localhost:5001/ved-app:%BUILD_NUMBER%'
                bat '"C:\\Users\\STUDENT\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" push localhost:5001/ved-app:latest'
            }
        }
    }

    post {
        success {
            echo 'Pipeline succeeded!'
        }
    }
}
