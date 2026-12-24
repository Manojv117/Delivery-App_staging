
pipeline {
    agent any

    options {
        timestamps()
    }

    environment {
        STAGING_DIR = '/var/jenkins_staging/Delivery-App_staging'
    }

    stages {

        stage('1. Checkout') {
            steps {
                echo 'Retrieving source code from GitHub'
                checkout scm
            }
        }

        stage('2. Validation') {
            steps {
                echo 'Validating application files'

                sh '''
                    if [ ! -f index.html ]; then
                        echo "Application file is missing"
                        exit 1
                    fi

                    grep -q "Food Delivery Application" index.html
                    grep -q "Pizza" index.html
                    grep -q "Burger" index.html

                    echo "Application validation successful"
                '''
            }
        }

        stage('3. Build and Package') {
            steps {
                echo 'Creating application package'

                sh '''
                    rm -f food-delivery.zip
                    zip food-delivery.zip index.html

                    echo "Application package created"
                '''

                archiveArtifacts artifacts: 'food-delivery.zip',
                                 fingerprint: true
            }
        }

        stage('4. Deploy to Staging') {
            steps {
                echo 'Deploying application to staging'

                sh '''
                    mkdir -p "$STAGING_DIR"
                    rm -rf "$STAGING_DIR"/*

                    unzip -o food-delivery.zip \
                        -d "$STAGING_DIR"

                    echo "Deployment successful"
                '''
            }
        }

        stage('5. Smoke Testing') {
            steps {
                echo 'Verifying staging deployment'

                sh '''
                    APP="$STAGING_DIR/index.html"

                    test -f "$APP"
                    grep -q "Food Delivery Application" "$APP"
                    grep -q "Pizza" "$APP"
                    grep -q "Burger" "$APP"

                    echo "Staging smoke test passed"
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Application deployed and verified.'
        }

        failure {
            echo 'FAILURE: Check Jenkins Console Output.'
        }
    }
}
