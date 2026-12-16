
pipeline {
    agent any

    tools {
        jdk 'JDK25'
        maven 'Maven3'
    }

    stages {

        stage('Fix POM Formatting') {
            steps {
                echo 'Removing leading whitespace from pom.xml'

                powershell '''
                    $path = "pom.xml"

                    $content = [System.IO.File]::ReadAllText($path)

                    $content = $content.TrimStart(
                        [char[]]@(13, 10, 32, 9)
                    )

                    $encoding = New-Object System.Text.UTF8Encoding($false)

                    [System.IO.File]::WriteAllText(
                        $path,
                        $content,
                        $encoding
                    )

                    Write-Host "POM formatting corrected."

                    Get-Content $path -TotalCount 5
                '''
            }
        }

        stage('Build') {
            steps {
                echo 'Building Maven project and running tests'
                bat 'mvn -B clean package'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo 'Running SonarQube analysis'

                withSonarQubeEnv('SonarQube') {
                    bat 'mvn -B sonar:sonar'
                }
            }
        }

        stage('Quality Gate') {
            steps {
                echo 'Checking SonarQube Quality Gate'

                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate(abortPipeline: true)
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Maven Build and SonarQube Analysis completed!'
        }

        failure {
            echo 'FAILURE: Check Console Output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
