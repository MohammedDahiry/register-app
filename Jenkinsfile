pipeline {
    agent { label 'Jenkins-Agent' }
    tools {
        maven 'Maven3'
        jdk 'Java21'
    }
    stages {
        stage('cleanup Workspace') {
            steps {
                cleanWs()
            }
        }
        stage ('Checkout from SCM') {
            steps {
                git branch: 'main', credentialsId: 'github' , url: 'https://github.com/MohammedDahiry/register-app.git'
            }
        }
        stage('Build Application') {
            steps {
                sh 'mvn clean package'
            }
        }
         stage('Test  Application') {
            steps {
                sh 'mvn test'
            }
        }
    }
}