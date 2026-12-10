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

        stage('Build') {
            steps {
                sh '''
                    docker build -t fictional-fiesta .
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker run -d --name fictional-fiesta -p 80:5500 fictional-fiesta

                    # Wait for Flask to start, then check that it responds.
                    for attempt in $(seq 1 10); do
                        if curl --fail --silent http://localhost:80/; then
                            echo "Application responded successfully."
                            exit 0
                        fi

                        echo "Waiting for application to start... ($attempt/10)"
                        sleep 2
                    done

                    echo "Application did not respond. Container logs:"
                    docker logs fictional-fiesta
                    exit 1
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
