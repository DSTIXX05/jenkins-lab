pipeline {
    agent { label 'build-agent' }

    environment {
        APP_NAME = 'jenkins-lab-app'
    }

    stages {
        stage('Checkout & Info') {
            steps {
                echo "Building ${APP_NAME} on node: ${env.NODE_NAME}"
                sh 'uname -a'
            }
        }
        stage('Build & Test') {
            steps {
                sh '''
                    echo "Running simulated build and tests..."
                    mkdir -p build
                    echo "Build artifact v${BUILD_NUMBER}" > build/artifact.txt
                '''
            }
        }
        stage('Archive Artifact') {
            steps {
                archiveArtifacts artifacts: 'build/artifact.txt', fingerprint: true
            }
        }
    }

    post {
        always {
            cleanWs()
        }
        success {
            echo "Build #${BUILD_NUMBER} succeeded!"
        }
    }
}