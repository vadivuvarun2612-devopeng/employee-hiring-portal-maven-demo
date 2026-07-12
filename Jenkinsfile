@Library('jenkins-shared-library-demo') _

pipeline {
    agent any

    stages {
        stage('Docker Build') {
    steps {
        bat 'docker build -t employee-hiring-portal:v1 .'
    }
}

        stage('Test') {
            steps {
                testApp()
            }
        }

        stage('Deploy') {
            steps {
                deployApp()
            }
        }
    }
}