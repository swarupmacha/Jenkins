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
    post {
        always{
            echo 'I will always say hello again'
        }
        success{
            echo 'Build is success'
        }
        failure {
            echo " build was failed"
        }
    }
}