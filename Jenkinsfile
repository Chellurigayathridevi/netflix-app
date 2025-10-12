pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo "Building Netflix App..."
            }
        }
    }

    post {
        always {
            emailext to: 'chgdevi714@gmail.com',
                     subject: "Jenkins Build - ${currentBuild.currentResult}",
                     body: "Build status: ${currentBuild.currentResult}"
        }
    }
}
stage('SonarQube Analysis') {
    steps {
        script {
            def scannerHome = tool 'sonar-scanner'
            withSonarQubeEnv('SonarQubeServer') {
                sh "${scannerHome}/bin/sonar-scanner"
            }
        }
    }
}

