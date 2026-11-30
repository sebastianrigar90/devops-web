pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        REPO_URL = 'https://github.com/sebastianrigar90/devops-web.git'  // cambiar
        IMAGE    = 'docker.io/sebastianrigar90/devops-web'               // cambiar
        TAG      = "${env.BUILD_NUMBER}"
    }

    stages {
        stage('Clonar repositorio') {
            steps {
                git url: "${REPO_URL}", branch: 'main'
            }
        }

        stage('Construir imagen Docker') {
            steps {
                sh 'docker build -t "$IMAGE:$TAG" .'
            }
        }

        stage('Publicar en registro') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                                  usernameVariable: 'REG_USER',
                                                  passwordVariable: 'REG_PASS')]) {
                    sh 'echo "$REG_PASS" | docker login -u "$REG_USER" --password-stdin docker.io'
                    sh 'docker push "$IMAGE:$TAG"'
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout docker.io || true'
        }
    }
}
