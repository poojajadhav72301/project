pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out code...'
                checkout scm
            }
        }

        stage('Validate HTML') {
            steps {
                echo 'Validating HTML file...'
                sh 'ls -l'
                sh 'cat index.html'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying HTML page...'
                // Example: copy files to web server folder
                // sh 'cp index.html /var/www/html/'
            }
        }
    }

    post {
        success {
            echo 'Build completed successfully!'
        }

        failure {
            echo 'Build failed!'
        }
    }
}
