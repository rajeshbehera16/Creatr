pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "your-dockerhub-username/nextjs-convex-app"
        REGISTRY_CREDENTIALS = credentials('dockerhub-credentials')
        SONARQUBE = 'SonarQubeServer'
        KUBECONFIG_CREDENTIAL = credentials('kubeconfig')
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/yourname/your-nextjs-project.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm ci'
            }
        }

        stage('Lint & Test') {
            steps {
                sh 'npm run lint'
                sh 'npm run test'
            }
        }

        stage('Code Quality Analysis') {
            steps {
                withSonarQubeEnv('SonarQubeServer') {
                    sh 'npx sonar-scanner'
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${DOCKER_IMAGE}:${BUILD_NUMBER} ."
            }
        }

        stage('Push to Docker Registry') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                    echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                    docker push ${DOCKER_IMAGE}:${BUILD_NUMBER}
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withKubeConfig([credentialsId: 'kubeconfig']) {
                    sh '''
                    helm upgrade --install nextjs-app ./helm \
                        --set image.repository=${DOCKER_IMAGE} \
                        --set image.tag=${BUILD_NUMBER}
                    '''
                }
            }
        }

        stage('Post-Deployment Monitoring') {
            steps {
                echo 'Triggering Prometheus scrape and Grafana dashboard refresh...'
            }
        }
    }

    post {
        success {
            slackSend(channel: '#ci-cd', message: "✅ Build #${BUILD_NUMBER} succeeded and deployed.")
        }
        failure {
            slackSend(channel: '#ci-cd', message: "❌ Build #${BUILD_NUMBER} failed.")
        }
    }
}
