pipeline {
    agent any

    environment {
        VENV = "venv"
        DEPLOY_DIR = "/tmp/flask_deploy"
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
                sh '''
                python3 -m venv $VENV
                . $VENV/bin/activate
                pip install --upgrade pip
                pip install -r requirements.txt
                '''
            }
        }

        stage('Run Unit Tests') {
            steps {
                sh '''
                . $VENV/bin/activate
                pytest
                '''
            }
        }

        stage('Build App') {
            steps {
                sh '''
                mkdir -p build
                cp app.py requirements.txt build/
                '''
            }
        }

        stage('Deploy App (Simulated)') {
            steps {
                sh '''
                rm -rf $DEPLOY_DIR
                mkdir -p $DEPLOY_DIR
                cp -r build/* $DEPLOY_DIR/
                echo "Deployment completed to $DEPLOY_DIR"
                '''
            }
        }
    }
}

