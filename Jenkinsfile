pipeline {
    agent any

    environment {
        CONTAINER_NAME = 'goopy-app'
        IMAGE_NAME     = 'goopy-app'
        APP_PORT       = '8003'
        PUBLIC_URL     = 'https://whitemount-t3.sr.unh.edu/'
        MODELS_DIR     = "${WORKSPACE}/backend/train/models"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                echo "Building branch: ${env.BRANCH_NAME}"
            }
        }

        stage('Lint / Static Checks') {
            steps {
                sh '''
                    pip install --quiet flake8 --break-system-packages
                    # Only check backend (ignore scraper/train for now)
                    flake8 backend/ \
                        --max-line-length=120 \
                        --exclude=backend/train/,backend/services/compression_service.py \
                        --ignore=E501,W503 \
                        --count --statistics || true
                '''
            }
        }

        stage('Smoke Tests') {
            steps {
                sh '''
                    pip install --quiet -r requirements.txt --break-system-packages

                    # Initialize the gold DB if it doesn't exist
                    python backend/data/migrate_gold_db.py || true

                    # Run a small subset so CI stays fast
                    cd automation_testing
                    python run_tests.py --goldset smoke_gold.jsonl
                '''
            }
            post {
                always {
                    // Archive the test report as a Jenkins artifact
                    archiveArtifacts artifacts: 'automation_testing/reports/**/*',
                                     allowEmptyArchive: true
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                        --tag ${IMAGE_NAME}:${BUILD_NUMBER} \
                        --tag ${IMAGE_NAME}:latest \
                        .
                '''
            }
        }

        stage('Deploy') {
            // Only deploy from main branch
            when {
                branch 'main'
            }
            steps {
                sh '''
                    echo "Stopping old container..."
                    docker stop ${CONTAINER_NAME} || true
                    docker rm   ${CONTAINER_NAME} || true

                    echo "Starting new container..."
                    docker run -d \
                        --name ${CONTAINER_NAME} \
                        --restart unless-stopped \
                        -p ${APP_PORT}:${APP_PORT} \
                        -v ${MODELS_DIR}:/app/backend/train/models \
                        -e PUBLIC_URL=${PUBLIC_URL} \
                        ${IMAGE_NAME}:latest

                    echo "Waiting for app to be ready..."
                    sleep 15

                    # Basic health check
                    curl -sf http://localhost:${APP_PORT}/chat \
                        -X POST \
                        -H "Content-Type: application/json" \
                        -H "X-Session-Id: jenkins-healthcheck" \
                        -d "{\\"message\\": \\"hello\\"}" \
                        | grep -q "answer" && echo "Health check passed" \
                        || (echo "Health check FAILED" && exit 1)
                '''
            }
        }

        stage('Cleanup Old Images') {
            when {
                branch 'main'
            }
            steps {
                // Keep last 3 builds, remove the rest
                sh '''
                    docker images ${IMAGE_NAME} --format "{{.Tag}}" \
                        | grep -v latest \
                        | sort -n \
                        | head -n -3 \
                        | xargs -r -I{} docker rmi ${IMAGE_NAME}:{} || true
                '''
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded on branch ${env.BRANCH_NAME}"
            // Add email/Teams notification here if wanted
        }
        failure {
            echo "Pipeline FAILED on branch ${env.BRANCH_NAME}"
            // emailext(
            //     subject: "Jenkins BUILD FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
            //     body: "Check console: ${env.BUILD_URL}",
            //     to: "grad.school@unh.edu"
            // )
        }
        always {
            cleanWs()  // Clean workspace after every run
        }
    }
}
