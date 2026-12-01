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

        stage('Docker Build and Trivy Scan') {
            when {
                branch 'dev'
            }
            steps {
                sh '''
                    set -eu

                    echo 'Scanning Composer dependencies, including development dependencies'
                    trivy fs --scanners vuln --pkg-types library --include-dev-deps --severity CRITICAL --exit-code 1 .

                    image="php-task-manager:dev-${BUILD_NUMBER}"
                    docker build --pull -t "$image" .
                    docker image inspect --format 'Built {{.Id}} with tags {{json .RepoTags}}' "$image"

                    echo "Scanning local Docker image $image"
                    trivy image --image-src docker --scanners vuln --severity CRITICAL --exit-code 1 --ignorefile .trivyignore.dev-image.yaml --show-suppressed "$image"                '''
            }
        }
        stage('Publish to Docker Hub') {
            when {
                branch 'dev'
            }
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-push',
                    usernameVariable: 'DOCKERHUB_USER',
                    passwordVariable: 'DOCKERHUB_TOKEN'
                )]) {
                    sh '''
                        set +x
                        set -eu

                        DOCKER_CONFIG="$(mktemp -d)"
                        export DOCKER_CONFIG
                        trap 'docker logout >/dev/null 2>&1 || true; rm -rf -- "$DOCKER_CONFIG"' EXIT

                        printf '%s' "$DOCKERHUB_TOKEN" |
                            docker login --username "$DOCKERHUB_USER" --password-stdin

                        tag="dev-${BUILD_NUMBER}"
                        remote_image="${DOCKERHUB_USER}/php-task-manager:${tag}"

                        docker tag "php-task-manager:${tag}" "$remote_image"
                        docker push "$remote_image"
                    '''
                }
            }
        }
        
    }
}

