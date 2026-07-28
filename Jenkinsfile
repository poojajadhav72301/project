pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building HTML project...'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing HTML files...'
            }
        }

       stage('Deploy') {
           steps {
               sh 'cp index.html /var/www/html/'
        }
      }
   } 
}
