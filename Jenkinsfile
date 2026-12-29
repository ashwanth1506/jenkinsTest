
pipeline {

    agent any

    parameters {
        choice(
            name: 'ENVIRONMENT',
            choices: ['dev', 'test', 'prod'],
            description: 'Select deployment environment'
        )
    }

    environment {
        APP_NAME = 'maven-jenkins-demo'
        VERSION = '1.0'

        MY_SECRET = credentials('my-secret')
    }

    tools {
        maven 'Maven-3.9'
    }

    stages {

        stage('Checkout') {
            steps {
                git(
                    branch: 'main',
                    url: 'https://github.com/ashwanth1506/jenkinsTest.git'
                )
            }
        }

        stage('Check Agent') {
            steps {
                sh '''
                    echo "===== AGENT INFORMATION ====="
                    echo "Agent: $(hostname)"
                    echo "Workspace: $WORKSPACE"

                    echo "Java Version:"
                    java -version

                    echo "Maven Version:"
                    mvn -version
                '''
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Tests') {
            parallel {

                stage('Unit Tests') {
                    steps {
                        sh 'mvn test'
                    }
                }

                stage('Java Check') {
                    steps {
                        sh 'java -version'
                    }
                }
            }
        }

        stage('Environment Info') {
            steps {
                sh '''
                    echo "===== ENVIRONMENT ====="
                    echo "Application: $APP_NAME"
                    echo "Version: $VERSION"
                    echo "Environment: $ENVIRONMENT"
                    echo "Job: $JOB_NAME"
                    echo "Build Number: $BUILD_NUMBER"
                    echo "Workspace: $WORKSPACE"
                '''
            }
        }

        stage('Credential Test') {
            steps {
                echo 'Credentials are configured.'
                echo 'Secret values will not be printed.'
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package -DskipTests'
            }
        }

        stage('Production Approval') {
            when {
                expression {
                    params.ENVIRONMENT == 'prod'
                }
            }

            steps {
                input(
                    message: 'Deploy to production?',
                    ok: 'Approve'
                )
            }
        }

        stage('Deploy') {
            when {
                expression {
                    params.ENVIRONMENT == 'prod'
                }
            }

            steps {
                sh '''
                    echo "========================="
                    echo "Deploying application"
                    echo "Environment: $ENVIRONMENT"
                    echo "Application: $APP_NAME"
                    echo "========================="
                '''
            }
        }
    }

    post {

        success {
            echo 'Pipeline completed successfully!'
            archiveArtifacts artifacts: 'target/*.jar'
        }

        failure {
            echo 'Pipeline failed!'
        }

        always {
            echo 'Pipeline has finished.'
        }
    }
}
