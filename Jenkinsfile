pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/harishshivakumar2k06/HelloCICD.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t hellocicd:latest .'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker rm -f mycicdapp || true'
                sh 'docker run -d --name mycicdapp hellocicd:latest'
            }
        }
    }
}
