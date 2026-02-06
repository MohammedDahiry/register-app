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
    }
}