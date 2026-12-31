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
    sh '''
        echo "WORKSPACE=$WORKSPACE"
        echo "--- @tmp contents ---"
        ls -laR "${WORKSPACE}@tmp" || true
        echo "--- AWS env var names (values not printed) ---"
        env | grep '^AWS_' | cut -d= -f1
        echo "--- files that mention AWS creds ---"
        grep -rIl "aws_access_key_id\\|AWS_SECRET" "${WORKSPACE}@tmp" 2>/dev/null || echo "none found"
    '''
}
            }
        }
    }
}

