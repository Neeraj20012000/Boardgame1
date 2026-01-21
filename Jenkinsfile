pipeline {
    agent any
    tools{
        maven 'maven3.9'
        jdk 'JDK17'
    }
    stages {
        stage('Git Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Neeraj20012000/Boardgame1.git'
            }
        }
        
          stage('Compile') {
            steps {
               sh 'mvn compile'
            }
        }
        
          stage('test') {
            steps {
                sh 'mvn test'
            }
        }
        
          stage('Build') {
            steps {
                sh 'mvn package'
            }
        }
    }
}
