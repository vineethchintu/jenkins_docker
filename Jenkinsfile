pipeline {
    agent any

    stages {
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t test-jenkins-docker .'
            }
        }

        stage('Run Hello-World Container') {
            steps {
                sh 'docker run --rm test-jenkins-docker'
            }
        }

        stage('Run Official Hello-World') {
            steps {
                sh 'docker run --rm hello-world'
            }
        }
    }
}
