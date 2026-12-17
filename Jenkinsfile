pipeline {
    agent {
        label 'k8 agent 2'
    }

    parameters {
        choice(
            name: 'ACTION',
            choices: ['DEPLOY', 'ROLLBACK'],
            description: 'Choose deployment or rollback'
        )

        string(
            name: 'IMAGE_TAG',
            defaultValue: 'v2',
            description: 'Docker image version to deploy'
        )

        string(
            name: 'ROLLBACK_REVISION',
            defaultValue: '1',
            description: 'Helm revision to restore'
        )
    }

    environment {
        DOCKER_IMAGE = 'diyanshi/assignhelm'
        DOCKER_CREDENTIALS = 'dockerhub credentials'
        RELEASE_NAME = 'assignhelm'
        NAMESPACE = 'assignhelm'
        CHART_PATH = './assignhelm'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/divyap612/assignhelm.git'
            }
        }

        stage('Build and Push Docker Image') {
            when {
                expression { params.ACTION == 'DEPLOY' }
            }
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: "${DOCKER_CREDENTIALS}",
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        docker build -t ${DOCKER_IMAGE}:${IMAGE_TAG} .
                        echo "$DOCKER_PASS" | docker login \
                            -u "$DOCKER_USER" --password-stdin
                        docker push ${DOCKER_IMAGE}:${IMAGE_TAG}
                        docker logout
                    '''
                }
            }
        }

        stage('Helm Deploy') {
            when {
                expression { params.ACTION == 'DEPLOY' }
            }
            steps {
                sh '''
                    helm upgrade --install ${RELEASE_NAME} ${CHART_PATH} \
                        --namespace ${NAMESPACE} \
                        --create-namespace \
                        --set image.repository=${DOCKER_IMAGE} \
                        --set image.tag=${IMAGE_TAG} \
                        --wait --timeout 5m
                '''
            }
        }

        stage('Helm Rollback') {
            when {
                expression { params.ACTION == 'ROLLBACK' }
            }
            steps {
                sh '''
                    helm rollback ${RELEASE_NAME} ${ROLLBACK_REVISION} \
                        --namespace ${NAMESPACE} \
                        --wait --timeout 5m
                '''
            }
        }

        stage('Verify Helm History') {
            steps {
                sh '''
                    helm history ${RELEASE_NAME} -n ${NAMESPACE}
                    kubectl get pods -n ${NAMESPACE}
                    kubectl get deployment -n ${NAMESPACE}
                '''
            }
        }
    }
}
