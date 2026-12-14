pipeline {
    agent { label 'aws-ec2' }

    options {
        skipDefaultCheckout()
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Fetching code from GitHub'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Installing application dependencies'
                sh '''
                    python3 -m venv venv
                    venv/bin/pip install -r requirements.txt
                '''
            }
        }

        stage('Test') {
            steps {
                echo 'Running application tests'
                sh 'venv/bin/python -m pytest -v'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Application is ready for deployment'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline Successful'
        }

        failure {
            echo 'CI/CD Pipeline Failed'
        }
    }
}
