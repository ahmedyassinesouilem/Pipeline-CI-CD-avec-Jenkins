pipeline {
    agent {
        label 'java'
    }

    stages {
        stage('Verification') {
            steps {
                sh 'java -version'
                sh 'mvn -version'
                sh 'git --version'
            }
        }
    }
}
