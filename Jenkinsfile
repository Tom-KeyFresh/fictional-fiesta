
pipeline {
    agent any

    stages {

        stage('Init') {
            steps {
                sh '''
                    docker rm -f fictional-fiesta || true
                '''
            }
        }

        stage('Trivy Filesystem Scan') {
            steps {
                sh '''
                    trivy fs --format json --output trivy-fs-report.json .
                '''
            }
        }

    }

    post {
        always {
            archiveArtifacts artifacts: 'trivy-fs-report.json', allowEmptyArchive: true
        }
    }
}
