
pipeline {
    agent any

    tools {
        jdk 'JDK21'
    }

    stages {

        stage('Build Information') {
            steps {
                echo 'Checking Java and Maven versions'
                sh 'java -version'
                sh 'mvn -version'
            }
        }

        stage('Build Application') {
            steps {
                echo 'Building Spring Boot Application'
                sh 'mvn -B clean package'
            }
        }

        stage('Verify JAR') {
            steps {
                sh 'ls -lh target/*.jar'
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: 'target/*.jar',
                             fingerprint: true
            echo 'Build completed successfully!'
        }

        failure {
            echo 'Build failed. Please check the console output.'
        }
    }
}
