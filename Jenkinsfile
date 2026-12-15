pipeline {
    agent {
        node {
                label 'ROBOSHOP'
        }
    }
    environment {
        COURSE = "JENKIS"
    }
    options {
        disableConcurrentBuilds()
        timeout(time: 5, unit: 'MINUTES')
    }
    parameters {
        string(name: 'PERSON', defaultValue: 'Mr Jenkins', description: 'Who should I say hello to?')
        text(name: 'BIOGRAPHY', defaultValue: '', description: 'Enter some information about the person')
        booleanParam(name: 'DEPLOY', defaultValue: false, description: 'Toggle this value')
        choice(name: 'CHOICE', choices: ['One', 'Two', 'Three'], description: 'Pick something')
        password(name: 'PASSWORD', defaultValue: 'SECRET', description: 'Enter a password')
    }
    stages{
        stage ('Build'){
            steps{
                script {
                    sh """
                        echo "building"
                        echo $COURSE
                    """
                }
            }
        }
        stage ('testing'){
            steps{
                 script {
                    sh """
                        echo "Testing"
                        echo "Hello ${params.PERSON}"
                        echo "Biography: ${params.BIOGRAPHY}"
                        echo "Toggle: ${params.TOGGLE}"
                        echo "Choice: ${params.DEPLOY}" 
                        echo "Password: ${params.PASSWORD}"  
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