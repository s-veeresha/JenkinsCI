
pipeline {
    agent any

    tools {
        jdk 'JDK25'
        maven 'Maven3'
    }

    stages {

        stage('Inspect POM') {
            steps {
                echo 'Inspecting the actual POM downloaded by Jenkins'

                bat '''
                    echo ===== CURRENT DIRECTORY =====
                    cd

                    echo ===== POM FILE LOCATION =====
                    dir pom.xml

                    echo ===== FIRST 10 LINES =====
                    powershell -NoProfile -Command "Get-Content .\\pom.xml -TotalCount 10"

                    echo ===== FIRST 50 BYTES =====
                    powershell -NoProfile -Command "$b=[IO.File]::ReadAllBytes('pom.xml'); $n=[Math]::Min(49,$b.Length-1); [BitConverter]::ToString($b[0..$n])"
                '''
            }
        }

        stage('Build') {
            steps {
                bat 'mvn -B clean package'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    bat 'mvn -B sonar:sonar'
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }
    }

    post {
        success {
            echo 'Build and SonarQube analysis successful!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
