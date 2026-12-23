
pipeline {
    agent any

    environment {
        REGISTRY   = 'localhost:5000'
        IMAGE_NAME = 'student-demo-app'
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                echo 'Verifying Python syntax...'

                bat '"C:\\Users\\pruth\\AppData\\Local\\Programs\\Python\\Python39\\python.exe" -m py_compile app.py'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                echo "Building Docker image for Build #${BUILD_NUMBER}..."

                bat """
                "C:\\Users\\pruth\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker" build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% -t %REGISTRY%/%IMAGE_NAME%:latest .
                """
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                echo 'Pushing Docker images to local registry...'

                bat """
                "C:\\Users\\pruth\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker" push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%
                """

                bat """
                "C:\\Users\\pruth\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker" push %REGISTRY%/%IMAGE_NAME%:latest
                """
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded! Image ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} is available in the registry."
        }

        failure {
            echo 'Pipeline failed. Please check the Console Output.'
        }
    }
}
