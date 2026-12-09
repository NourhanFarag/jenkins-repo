pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 30, unit: 'MINUTES')
    }

    environment {
        DEPLOY_ENV = "${env.BRANCH_NAME == 'main' ? 'production' : (env.BRANCH_NAME == 'stg' ? 'staging' : (env.BRANCH_NAME == 'dev' ? 'dev' : 'unknown'))}"
    }

    stages {
        stage('Check Environment') {
            steps {
                script {
                    echo "Branch: ${env.BRANCH_NAME}"
                    echo "Environment: ${env.DEPLOY_ENV}"
                    if (env.DEPLOY_ENV == 'unknown') {
                        error("Branch ${env.BRANCH_NAME} is not mapped to any environment. Allowed branches: dev, stg, main")
                    }
                }
            }
        }

        stage('Build') {
            steps {
                sh 'echo Building for ${DEPLOY_ENV}'
            }
        }

        stage('Test') {
            steps {
                sh 'echo Running tests on ${DEPLOY_ENV}'
            }
        }

        stage('Deploy to Dev') {
            when {
                allOf {
                    branch 'dev'
                    environment name: 'DEPLOY_ENV', value: 'dev'
                }
            }
            steps {
                sh 'echo Deploying to DEV'
            }
        }

        stage('Deploy to Staging') {
            when {
                allOf {
                    branch 'stg'
                    environment name: 'DEPLOY_ENV', value: 'staging'
                }
            }
            steps {
                sh 'echo Deploying to STAGING'
            }
        }

        stage('Smoke Test') {
            when {
                environment name: 'DEPLOY_ENV', value: 'staging'
            }
            steps {
                sh 'echo Running smoke tests on staging'
            }
        }

        stage('Approval') {
            when {
                allOf {
                    branch 'main'
                    environment name: 'DEPLOY_ENV', value: 'production'
                }
            }
            steps {
                input message: 'Deploy to production?', ok: 'Deploy'
            }
        }

        stage('Deploy to Production') {
            when {
                allOf {
                    branch 'main'
                    environment name: 'DEPLOY_ENV', value: 'production'
                }
            }
            steps {
                sh 'echo Deploying to PRODUCTION'
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded on ${env.DEPLOY_ENV}"
        }
        failure {
            echo "Pipeline failed on ${env.DEPLOY_ENV}"
        }
        always {
            cleanWs()
        }
    }
}
