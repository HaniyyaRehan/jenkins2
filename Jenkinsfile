pipeline {
    agent any

    stages {
        stage('Clone Repository') {
            steps {
                git 'https://github.com/HaniyyaRehan/jenkins2.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building the HTML project...'
                // Add any build steps if necessary
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying to OpenShift...'
                // Add your OpenShift deployment commands here
            }
        }
    }

    post {
        success {
            echo 'Build and deployment successful!'
        }
        failure {
            echo 'Build or deployment failed.'
        }
    }
}
