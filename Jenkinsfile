  GNU nano 8.7.1                                 Jenkinsfile
pipeline {
    agent any

    options {
        skipDefaultCheckout()
        disableConcurrentBuilds()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo "Checked out ${env.BRANCH_NAME}"
            }
        }
        stage('Gitleaks') {
            steps {
                sh 'gitleaks git --log-opts=HEAD --redact=100 --exit-code=1 .'
            }
        }
        stage('PHP Tests and Coverage') {
            when {
                branch 'dev'
            }
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'php-task-manager-test-db',
                    usernameVariable: 'DB_USER',
                    passwordVariable: 'DB_PASSWORD'
                )]) {
                    sh '''
                        set -eu
                        export DB_HOST=127.0.0.2

                        composer install --no-interaction --prefer-dist --no-progress

                        mkdir -p build/coverage
                        rm -f build/coverage/clover.xml
                        XDEBUG_MODE=coverage php vendor/bin/phpunit \
                            --coverage-clover build/coverage/clover.xml

                        test -s build/coverage/clover.xml
                        echo "Generated build/coverage/clover.xml"
                    '''
                }
            }
        }
        stage('SonarQube Analysis and Quality Gate') {
            when {
                branch 'dev'
            }
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'
                    withSonarQubeEnv('SonarQube') {
                        withEnv(["PATH+SONAR=${scannerHome}/bin"]) {
                            sh 'sonar-scanner -Dsonar.qualitygate.wait=true -Dsonar.qualitygate.timeout=300'
                        }
                    }
                }
            }
        }
        
    }
}




