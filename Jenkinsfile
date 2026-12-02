
pipeline {
    agent any

    tools {
        jdk 'JDK21'
    }

    environment {
        APP_SERVER = '172.31.24.148'
        APP_USER = 'ubuntu'
        APP_DIR = '/home/ubuntu/springboot-cicd-demo'
        JAR_NAME = 'cicd-demo-0.0.1-SNAPSHOT.jar'
    }

    stages {

        // Stage 1: Checkout source code
        stage('Checkout') {
            steps {
                echo 'Checking out source code from GitHub'
            }
        }

        // Stage 2: Check Java and Maven
        stage('Build Information') {
            steps {
                echo 'Checking Java and Maven versions'

                sh 'java -version'
                sh 'mvn -version'
            }
        }

        // Stage 3: Build application
        stage('Build Application') {
            steps {
                echo 'Building Spring Boot application'

                sh 'mvn -B clean package'
            }
        }

        // Stage 4: Verify generated JAR
        stage('Verify JAR') {
            steps {
                echo 'Checking generated JAR file'

                sh 'ls -lh target/*.jar'
            }
        }

        // Stage 5: Archive JAR
        stage('Archive Artifact') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar',
                                 fingerprint: true

                echo 'JAR archived successfully'
            }
        }

        // Stage 6: Test SSH connection
        stage('Test SSH Connection') {
            steps {
                withCredentials([
                    sshUserPrivateKey(
                        credentialsId: 'app-ec2-ssh-key',
                        keyFileVariable: 'SSH_KEY',
                        usernameVariable: 'SSH_USER'
                    )
                ]) {
                    sh '''
                        ssh -i "$SSH_KEY" \
                            -o StrictHostKeyChecking=accept-new \
                            -o BatchMode=yes \
                            "$SSH_USER@$APP_SERVER" \
                            "echo SSH connection successful && hostname && whoami"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo '======================================'
            echo 'JENKINS CI PIPELINE SUCCESSFUL'
            echo '======================================'
        }

        failure {
            echo '======================================'
            echo 'PIPELINE FAILED - CHECK CONSOLE OUTPUT'
            echo '======================================'
        }

        always {
            echo 'Pipeline execution completed'
        }
    }
}
