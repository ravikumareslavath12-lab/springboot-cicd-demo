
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

        stage('Checkout') {
            steps {
                echo 'Source code checked out from GitHub'
            }
        }

        stage('Build Information') {
            steps {
                sh 'java -version'
                sh 'mvn -version'
            }
        }

        stage('Build Application') {
            steps {
                echo 'Building Spring Boot application'
                sh 'mvn -B clean package'
            }
        }

        stage('Verify JAR') {
            steps {
                sh 'ls -lh target/$JAR_NAME'
            }
        }

        stage('Archive Artifact') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar',
                                 fingerprint: true
            }
        }

        stage('Deploy to Application EC2') {
            steps {
                withCredentials([
                    sshUserPrivateKey(
                        credentialsId: 'app-ec2-ssh-key',
                        keyFileVariable: 'SSH_KEY',
                        usernameVariable: 'SSH_USER'
                    )
                ]) {
                    sh '''
                        echo "Transferring application JAR..."

                        scp -i "$SSH_KEY" \
                            -o StrictHostKeyChecking=accept-new \
                            target/$JAR_NAME \
                            "$SSH_USER@$APP_SERVER:$APP_DIR/target/$JAR_NAME.new"

                        echo "Replacing old JAR and restarting service..."

                        ssh -i "$SSH_KEY" \
                            -o StrictHostKeyChecking=accept-new \
                            "$SSH_USER@$APP_SERVER" \
                            "mv '$APP_DIR/target/$JAR_NAME.new' '$APP_DIR/target/$JAR_NAME' && sudo systemctl restart cicd-demo.service && sleep 5 && sudo systemctl is-active cicd-demo.service"

                        echo "Deployment completed successfully!"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo '======================================'
            echo 'CI/CD PIPELINE COMPLETED SUCCESSFULLY'
            echo '======================================'
        }

        failure {
            echo 'PIPELINE FAILED - CHECK CONSOLE OUTPUT'
        }

        always {
            echo 'Pipeline execution completed'
        }
    }
}
