
pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code from GitHub'
                checkout scm
                bat 'dir'
            }
        }

        stage('Build') {
            steps {
                echo 'Starting Build Stage'

                bat '''
                    if not exist build mkdir build
                    copy /Y index.txt build\\index.txt
                    echo Build completed successfully
                '''
            }
        }

        stage('Test') {
            steps {
                echo 'Starting Test Stage'

                bat '''
                    if not exist build\\index.txt exit /b 1

                    for %%A in (build\\index.txt) do (
                        if %%~zA EQU 0 exit /b 1
                    )

                    echo Test passed successfully
                '''
            }
        }

        stage('Deploy') {
            steps {
                echo 'Starting Deploy Stage'

                bat '''
                    if not exist deploy mkdir deploy
                    copy /Y build\\index.txt deploy\\index.txt
                    echo Deployment completed successfully
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully!'
        }

        failure {
            echo 'Pipeline execution failed!'
        }
    }
}
