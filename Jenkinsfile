pipeline {
    agent any

    environment {
        REGISTRY = 'ghcr.io'
        IMAGE_NAME = 'va1l09/jekins-demo'
        IMAGE_TAG_LATEST = "${REGISTRY}/${IMAGE_NAME}:latest"
    }

    stages {
        stage('Prepare') {
            steps {
                echo 'Preparando el entorno...'
                sh 'docker --version'
                sh 'git --version'
                sh 'ls -la'
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Instalando dependencias...'
                sh 'docker run --rm -v "$PWD:/app" -w /app node:20-alpine npm install'
            }
        }

        stage('Test') {
            steps {
                echo 'Ejecutando pruebas...'
                sh 'docker run --rm -v "$PWD:/app" -w /app node:20-alpine npm test'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Construyendo imagen Docker...'
                sh 'docker build -t ${IMAGE_TAG_LATEST} .'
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
                        echo "$GITHUB_TOKEN" | docker login ghcr.io -u Va1l09 --password-stdin
                        docker push ${IMAGE_TAG_LATEST}
                    '''
                }
            }
        }

        stage('Verify Published Image') {
            steps {
                echo 'Verificando la imagen publicada...'
                sh 'docker image inspect ${IMAGE_TAG_LATEST}'
                echo "Imagen publicada: ${IMAGE_TAG_LATEST}"
            }
        }
    }

    post {
        success {
            echo 'Pipeline completado exitosamente.'
        }

        failure {
            echo 'El pipeline falló. Revisa la consola.'
        }

        always {
            sh 'docker logout ghcr.io || true'
        }
    }
}