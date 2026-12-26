pipeline {
    agent any

    tools {
        maven 'Maven-3.9'
        jdk 'JDK-17'
    }

    environment {
        AWS_REGION      = 'ap-south-1'
        AWS_ACCOUNT_ID  = '566750340365'
        ECR_REPO        = 'habitapp'
        ECR_REGISTRY    = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
        IMAGE_REPO      = "${ECR_REGISTRY}/${ECR_REPO}"
        IMAGE_TAG       = "${env.BUILD_NUMBER}-${env.GIT_COMMIT.take(7)}"
        FULL_IMAGE      = "${IMAGE_REPO}:${IMAGE_TAG}"
        SONAR_PROJECT   = 'habitapp'
        HELM_VALUES     = 'helm/habitapp/values.yaml'
        GIT_REPO_URL    = 'https://github.com/ArulRajJ-GIT/HabitApp.git'
    }

    stages {
        stage('1. Checkout') {
            steps {
                checkout scm
            }
        }

        stage('2. Maven Build & Test') {
            steps {
                sh 'mvn clean verify -B'
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('3. SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh """
                        mvn sonar:sonar \
                          -Dsonar.projectKey=${SONAR_PROJECT} \
                          -Dsonar.projectName=${SONAR_PROJECT}
                    """
                }
            }
        }

        stage('4. Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('5. Docker Build') {
            steps {
                sh "docker build -t ${FULL_IMAGE} -t ${IMAGE_REPO}:latest ."
            }
        }

        stage('6. Push Image to Amazon ECR') {
            steps {
                // Authenticates automatically using the EC2 IAM Role attached to the Jenkins server
                sh """
                    aws ecr get-login-password --region ${AWS_REGION} | \
                      docker login --username AWS --password-stdin ${ECR_REGISTRY}
                    docker push ${FULL_IMAGE}
                    docker push ${IMAGE_REPO}:latest
                    docker logout ${ECR_REGISTRY}
                """
            }
        }

        stage('7. Update Helm Configuration & Commit') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'github-pat', usernameVariable: 'GIT_USER', passwordVariable: 'GIT_TOKEN')]) {
                    sh """
                        sed -i 's|tag: ".*"|tag: "${IMAGE_TAG}"|g' ${HELM_VALUES}
                        git config user.name "jenkins-ci"
                        git config user.email "jenkins@example.com"
                        git add ${HELM_VALUES}
                        git commit -m "ci: bump habitapp image to ${IMAGE_TAG} [skip ci]" || exit 0
                        git push https://${GIT_USER}:${GIT_TOKEN}@${GIT_REPO_URL.replaceFirst('https://', '')} HEAD:main
                    """
                }
            }
        }
    }
}
