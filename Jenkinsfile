pipeline {
    agent any

    tools {
        // These names MUST match Jenkins Global Tool Configuration
        jdk 'JDK-11'
        maven 'Maven-3.9'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Verify Java & Maven') {
            steps {
                sh 'java -version'
                sh 'mvn -version'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package'
            }
        }
    }

    post {
        success {
            echo "✅ Build SUCCESS for branch: ${env.BRANCH_NAME}"
        }
        failure {
            echo "❌ Build FAILED for branch: ${env.BRANCH_NAME}"
        }
    }
}
