pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                checkout scm
                bat 'git log -1 --oneline'
            }
        }
        stage('Build') {
            steps {
                bat 'dir'
                bat 'type README.md'
            }
        }
        stage('Test') {
            steps {
                bat 'C:\\Users\\HP\\AppData\\Local\\Python\\bin\\python.exe -m pytest -v C:\\Users\\HP\\Desktop\\Python_Practical\\test_app.py'
            }
        }
        stage('Deploy') {
            steps {
                bat 'echo Deploying verified revision from SCM workspace...'
                bat 'git rev-parse --short HEAD'
            }
        }
    }
}
