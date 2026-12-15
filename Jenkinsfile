pipeline {
    agent {
        node {
                label 'ROBOSHOP'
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