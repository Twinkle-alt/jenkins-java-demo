pipeline {

    agent any

    tools {

        maven 'Maven'
    }

    stages {

        stage('Clone') {

            steps {

                echo 'Getting code from GitHub'

            }

        }

        stage('Compile') {

            steps {

                sh 'mvn clean compile'

            }

        }

        stage('Test') {

            steps {

                sh 'mvn test'

            }

        }

        stage('Package') {

            steps {

                sh 'mvn package'

            }

        }

    }

}
