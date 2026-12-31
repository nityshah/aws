pipeline {
    agent {
        label 'slaveNode'
    }
    parameters {
        choice(name: 'DEPLOY_TARGET', choices: ['NONE' , 'STAGE', 'PROD'], description: 'Deployment Target')
    }
    stages {
        stage('Deployment - Stage') {
            when {
                expression {
                    params.DEPLOY_TARGET == 'STAGE'
                }
            }
            steps {
                withAWS(credentials: 'aws-ci-user', region: 'ap-south-1') {
                    sh 'echo "Hello World"'
                }
            }
        }
    }
}

