pipeline {
    agent { label "dev"}; 

    environment {
        DOCKER_IMAGE = 'two-tier-flask-app'
    }

    stages {

        stage('Code Clone') {
            steps {
                git url: 'https://github.com/dakshahs/two-tier-flask-app.git',
                    branch: 'master'
            }
        }

        stage('Trivy File System Scan') {
            steps {
                sh 'trivy fs .'
            }
        }

        stage('Build') {
            steps {
                sh 'docker build -t two-tier-flask-app:latest .'
            }
        }

        stage('Test') {
            steps {
                sh '''
                    python3 -m venv .venv
                    .venv/bin/pip install -q -r requirements-dev.txt
                    .venv/bin/pytest
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerHubCreds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login \
                            -u "$DOCKER_USER" --password-stdin

                        docker tag two-tier-flask-app:latest \
                            "$DOCKER_USER/two-tier-flask-app:latest"

                        docker push "$DOCKER_USER/two-tier-flask-app:latest"

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker compose up -d --build flask-app'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the Console Output.'
        }
    }
}
