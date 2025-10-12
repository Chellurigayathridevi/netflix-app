pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo "Building Netflix app..."
            }
        }

        stage('Test') {
            steps {
                echo "Running tests..."
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying to server..."
            }
        }
    }

    post {
        always {
            echo "Pipeline finished successfully!"
        }
    }
}

