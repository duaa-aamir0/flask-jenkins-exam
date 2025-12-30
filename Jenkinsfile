pipeline {
    agent any

    environment {
        VENV = "venv"
        DEPLOY_DIR = "C:\\Users\\Duaa\\OneDrive\\Desktop\\i221753_SSD_Final\\Q2"
    }

    stages {

        stage('Clone Repository') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/duaa-aamir0/flask-jenkins-exam.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat '''
                python -m venv %VENV%
                call %VENV%\\Scripts\\activate
                python -m pip install --upgrade pip
                pip install -r requirements.txt
                '''
            }
        }

        stage('Run Unit Tests') {
            steps {
                bat '''
                call %VENV%\\Scripts\\activate
                pytest
                '''
            }
        }

        stage('Build App') {
            steps {
                bat '''
                if not exist build mkdir build
                copy app.py build\\
                copy requirements.txt build\\
                '''
            }
        }

        stage('Deploy App') {
            steps {
                bat '''
                if exist %DEPLOY_DIR% rmdir /s /q %DEPLOY_DIR%
                mkdir %DEPLOY_DIR%
                xcopy build %DEPLOY_DIR% /E /I /Y
                echo Deployment completed successfully
                '''
            }
        }
    }
}

