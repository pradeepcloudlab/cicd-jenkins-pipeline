
pipeline {

    agent {
        label 'docker-python'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        DOCKER_IMAGE = 'YOUR_DOCKERHUB_USERNAME/cicd-python-app'
        DEPLOY_HOST = 'YOUR_DEPLOYMENT_PRIVATE_IP'
    }

    stages {

        stage('Checkout Application') {
            steps {
                dir('app') {
                    deleteDir()

                    checkout([
                        $class: 'GitSCM',

                        branches: [[name: '*/main']],

                        userRemoteConfigs: [[
                            url: 'https://github.com/YOUR_GITHUB_USERNAME/cicd-python-app.git',
                            credentialsId: 'github-app-repo'
                        ]]
                    ])
                }
            }
        }

        stage('Build and Test') {
            steps {
                dir('app') {
                    sh '''
                        python3 -m venv .venv

                        . .venv/bin/activate

                        pip install --upgrade pip

                        pip install -r requirements.txt

                        pytest -v
                    '''
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                dir('app') {
                    sh '''
                        docker build --pull \
                          -t "$DOCKER_IMAGE:$BUILD_NUMBER" .
                    '''
                }
            }
        }

        stage('Push Docker Image') {
            steps {

                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {

                    sh '''
                        set +x

                        echo "$DOCKER_PASS" |
                          docker login \
                            --username "$DOCKER_USER" \
                            --password-stdin

                        docker push "$DOCKER_IMAGE:$BUILD_NUMBER"

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy Application') {
            steps {

                sshagent(credentials: ['deploy-server-ssh']) {

                    sh """
                        set -eu

                        ssh -o BatchMode=yes \
                            deployuser@${DEPLOY_HOST} '

                            docker pull ${DOCKER_IMAGE}:${BUILD_NUMBER}

                            docker rm -f cicd-python-app || true

                            docker run -d \
                                --name cicd-python-app \
                                --restart unless-stopped \
                                -p 80:5000 \
                                ${DOCKER_IMAGE}:${BUILD_NUMBER}
                        '
                    """
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    echo "Checking deployed application..."

                    for i in $(seq 1 10); do

                        if curl -fsS \
                          "http://$DEPLOY_HOST/health"; then

                            echo "Application is healthy!"
                            exit 0
                        fi

                        sleep 3
                    done

                    echo "Application health check failed"
                    exit 1
                '''
            }
        }
    }

    post {

        success {
            echo 'CI/CD completed successfully!'
            echo 'Application deployed successfully.'
        }

        failure {
            echo 'CI/CD pipeline failed.'
            echo 'Check Jenkins console output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
