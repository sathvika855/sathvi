pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                // Jenkins checks out the repo automatically
                checkout scm
            }
        }

        stage('List Files') {
            steps {
                sh 'ls -l'
            }
        }

        stage('Sleep') {
            steps {
                sh 'sleep 10'
            }
        }

        stage('Run') {
            steps {
                sh 'echo "Running final step..."'
            }
        }
    }
}

