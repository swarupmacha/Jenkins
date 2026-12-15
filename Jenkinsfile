pipeline {
    agent {
        node {
                label 'roboshop'
        }
    }
    stages{
        stage ('Build'){
            steps{
                script {
                    sh """
                        echo "building"
                    """
                }
            }
        }
        stage ('testing'){
            steps{
                 script {
                    sh """
                        echo "tetsing"
                    """
                }
            }
        }
        stage ('deploy'){
            steps{
                script {
                    sh """
                        echo "deploying"
                    """
                }
            }
        }
    }
}