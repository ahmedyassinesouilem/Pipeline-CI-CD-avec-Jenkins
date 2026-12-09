// Test du déclenchement automatique par webhook GitHub
// Test du déclenchement automatique par webhook GitHub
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
// test webhook 12:10:56
// test webhook 12:13:09
// test webhook 12:17:06
// test 12:20:02
// test 12:21:47
// test 12:25:59
