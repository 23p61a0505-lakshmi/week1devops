pipeline {
    agent any
    
    stages {
        stage('clone') {
            steps {
                git branch: 'master', url: 'https://github.com/23p61a0505-lakshmi/week1devops.git'
            }
        }
        stage('build') {
            steps {
                sh 'javac Hello.java'
            }
        }
        stage('run') {
            steps {
                sh 'java Hello'
            }
        }
    }
}
