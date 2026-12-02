pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out GLA Ajay Portal project'
            }
        }

        stage('Build') {
            steps {
                echo 'Building GLA Ajay Portal'
                sh 'test -f index.html'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing GLA Ajay Portal'
                sh 'grep -q "Welcome to GLA University" index.html'
            }
        }
    }
}
