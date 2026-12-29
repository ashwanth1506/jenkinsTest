
pipeline {
    agent any

    tools {
        maven 'Maven-3'
    }

    stages {

        stage('Welcome') {
            steps {
                echo 'Welcome to Jenkins on AWS EC2!'
            }
        }

        stage('Check Java') {
            steps {
                sh 'java -version'
            }
        }

        stage('Check Maven') {
            steps {
                sh 'mvn -version'
            }
        }

        stage('Check Git') {
            steps {
                sh 'git --version'
            }
        }

        stage('Success') {
            steps {
                echo 'Jenkins pipeline executed successfully!'
            }
        }
    }

    post {
        success {
            echo 'BUILD SUCCESSFUL!'
        }

        failure {
            echo 'BUILD FAILED!'
        }
    }
}
