
pipeline {
    agent any

    tools {
        jdk 'JDK25'
        maven 'Maven3'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                bat 'mvn -B clean package'
            }
        }

        stage('Docker Build') {
            steps {
                bat 'docker build -t veeresha22/calculator-app:latest .'
            }
        }

        stage('Docker Hub Login and Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-pat-new',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    powershell '''
                        $tokenFile = Join-Path $env:WORKSPACE "docker-token.txt"

                        try {
                            $encoding = New-Object System.Text.UTF8Encoding($false)

                            [System.IO.File]::WriteAllText(
                                $tokenFile,
                                $env:DOCKER_TOKEN,
                                $encoding
                            )

                            cmd.exe /c "docker login -u $env:DOCKER_USER --password-stdin < `"$tokenFile`""

                            if ($LASTEXITCODE -ne 0) {
                                exit 1
                            }

                            docker push veeresha22/calculator-app:latest

                            if ($LASTEXITCODE -ne 0) {
                                exit 1
                            }

                            docker logout
                        }
                        finally {
                            Remove-Item $tokenFile -Force -ErrorAction SilentlyContinue
                        }
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Calculator application built and pushed to Docker Hub successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
