pipeline {
    agent any
    triggers {
    pollSCM('* * * * *')
 }

    stages {

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t hello-devops:${BUILD_NUMBER} .'
            }
        }

        stage('Deploy Application') {
            steps {
                sh 'docker rm -f hello-devops || true'
                sh 'docker run -d --name hello-devops -p 8082:80 hello-devops:${BUILD_NUMBER}'
            }
        }
    }
}