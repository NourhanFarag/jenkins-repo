pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 30, unit: 'MINUTES')
    }

    environment {
        DOCKERHUB_USER = 'nourhan17'
        APP_NAME = 'new-app'

        DEPLOY_ENV = "${env.BRANCH_NAME == 'prod' ? 'production' : (env.BRANCH_NAME == 'stg' ? 'staging' : (env.BRANCH_NAME == 'dev' ? 'dev' : 'unknown'))}"
    }

    stages {

        stage('Check Environment') {
            steps {
                script {
                    echo "Branch: ${env.BRANCH_NAME}"
                    echo "Environment: ${env.DEPLOY_ENV}"

                    if (env.DEPLOY_ENV == 'unknown') {
                        error("Allowed branches: dev, stg, prod")
                    }

                    env.IMAGE_NAME = "${DOCKERHUB_USER}/${APP_NAME}-${env.BRANCH_NAME}"

                    echo "Docker Image: ${env.IMAGE_NAME}"
                }
            }
        }

        stage('Build') {
            steps {
                sh 'docker build -t "$IMAGE_NAME:latest" .'
            }
        }

        stage('Test') {
            steps {
                sh '''
                    docker run --rm --entrypoint python \
                    "$IMAGE_NAME:latest" -m py_compile hello.py
                '''
            }
        }

        stage('Smoke Test') {
            when {
                allOf {
                    branch 'stg'
                    environment name: 'DEPLOY_ENV', value: 'staging'
                }
            }

            steps {
                sh '''
                    docker run --rm --entrypoint python \
                    "$IMAGE_NAME:latest" \
                    -c "from hello import app; assert app.test_client().get('/').status_code == 200"
                '''
            }
        }

        stage('Approval') {
            when {
                allOf {
                    branch 'prod'
                    environment name: 'DEPLOY_ENV', value: 'production'
                }
            }

            steps {
                input message: 'Push to production?', ok: 'Approve'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        set +x

                        export DOCKER_CONFIG=$(mktemp -d)
                        trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                        echo "$DOCKER_PASS" | docker login \
                        -u "$DOCKER_USER" --password-stdin

                        docker push "$IMAGE_NAME:latest"

                        docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded on ${env.DEPLOY_ENV}"
            echo "Image pushed: ${env.IMAGE_NAME}:latest"
        }

        failure {
            echo "Pipeline failed on ${env.DEPLOY_ENV}"
        }

        always {
            cleanWs()
        }
    }
}
