pipeline {
    agent any

    environment {
        REGISTRY = 'ghcr.io'
        IMAGE_NAME = 'va1l09/jekins-demo'
        JENKINS_VOLUME = 'jenkins_home'
    }

    stages {
        stage('Prepare') {
            steps {
                echo 'Preparando el entorno...'

                sh 'docker --version'
                sh 'git --version'
                sh 'ls -la'

                script {
                    env.COMMIT_SHA = sh(
                        script: 'git rev-parse --short HEAD',
                        returnStdout: true
                    ).trim()

                    env.BUILD_TIMESTAMP = sh(
                        script: 'date +%Y%m%d-%H%M%S',
                        returnStdout: true
                    ).trim()

                    env.IMAGE_TAG_COMMIT =
                        "${env.REGISTRY}/${env.IMAGE_NAME}:${env.COMMIT_SHA}"

                    env.IMAGE_TAG_LATEST =
                        "${env.REGISTRY}/${env.IMAGE_NAME}:latest"

                    env.IMAGE_TAG_BUILD =
                        "${env.REGISTRY}/${env.IMAGE_NAME}:build-${env.BUILD_TIMESTAMP}"
                }

                echo "Commit: ${env.COMMIT_SHA}"
                echo "Fecha del build: ${env.BUILD_TIMESTAMP}"
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Instalando dependencias...'

                sh '''
                    docker run --rm \
                    -v jenkins_home:/var/jenkins_home \
                    -w /var/jenkins_home/workspace/jenkins-demo \
                    node:20-alpine npm install
                '''
            }
        }

        stage('Test') {
            steps {
                echo 'Ejecutando pruebas...'

                sh '''
                    docker run --rm \
                    -v jenkins_home:/var/jenkins_home \
                    -w /var/jenkins_home/workspace/jenkins-demo \
                    node:20-alpine npm test
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Construyendo imagen Docker...'

                sh '''
                    docker build -t ${IMAGE_TAG_COMMIT} .
                    docker tag ${IMAGE_TAG_COMMIT} ${IMAGE_TAG_LATEST}
                    docker tag ${IMAGE_TAG_COMMIT} ${IMAGE_TAG_BUILD}
                '''
            }
        }

        stage('Push to Registry') {
            steps {
                echo 'Publicando imagen en GitHub Container Registry...'

                withCredentials([
                    string(
                        credentialsId: 'github-token',
                        variable: 'GITHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        echo "$GITHUB_TOKEN" | docker login ghcr.io \
                        -u Va1l09 --password-stdin

                        docker push ${IMAGE_TAG_COMMIT}
                        docker push ${IMAGE_TAG_LATEST}
                        docker push ${IMAGE_TAG_BUILD}
                    '''
                }
            }
        }

        stage('Verify Published Image') {
            steps {
                echo 'Verificando la imagen publicada...'

                sh '''
                    docker image inspect ${IMAGE_TAG_COMMIT}
                    docker pull ${IMAGE_TAG_LATEST}

                    echo "Imagen por commit: ${IMAGE_TAG_COMMIT}"
                    echo "Imagen latest: ${IMAGE_TAG_LATEST}"
                    echo "Imagen por build: ${IMAGE_TAG_BUILD}"
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline completado exitosamente.'
            echo "Imagen publicada: ${env.IMAGE_TAG_COMMIT}"
        }

        failure {
            echo 'El pipeline falló. Revisa la consola.'
        }

        always {
            sh 'docker logout ghcr.io || true'
        }
    }
}