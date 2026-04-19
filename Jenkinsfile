pipeline {
    agent any

    stages {

        stage('Plan') {
            steps {
                echo '🎵 Shreya Ghoshal'
            }
        }

        stage('Code') {
            steps {
                echo '🎵 Arijit Singh'
            }
        }

        stage('Build') {
            steps {
                echo '🎵 Jonita Gandhi'
            }
        }

        stage('Test') {
            steps {
                echo '🎵 Dan + Shay'
            }
        }

        stage('Deploy') {
            steps {
                echo '🎵 Lizzy McAlpine'
            }
        }

    }

    post {
        success {
            echo '✅ Pipeline completed successfully!'
        }
        failure {
            echo '❌ Pipeline failed!'
        }
    }
}
