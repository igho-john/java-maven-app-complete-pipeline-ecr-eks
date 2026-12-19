#!/usr/bin/env groovy

// Adapted for: Jenkins in a container on EC2, ECR and EKS in ca-central-1.
// Credentials needed in Jenkins:
//   aws-jenkins   (Username with password: access key ID / secret key of the jenkins-eks user)
//   github-token  (Username with password: GitHub username / personal access token)
pipeline {
    agent any
    tools {
        maven 'Maven'
    }
    environment {
        AWS_REGION = 'ca-central-1'
        CLUSTER    = 'practice-eks'
        APP_NAME   = 'java-maven-app'
        GIT_REPO   = 'igho-john/java-maven-app-complete-pipeline-ecr-eks'   // change to your GitHub repo
    }
    stages {
        stage('increment version') {
            steps {
                script {
                    echo 'incrementing app version...'
                    // bash single quotes keep ${...} literal, so Maven (not bash) reads it
                    sh '''mvn build-helper:parse-version versions:set -DnewVersion='${parsedVersion.majorVersion}.${parsedVersion.minorVersion}.${parsedVersion.nextIncrementalVersion}' versions:commit'''
                    def matcher = readFile('pom.xml') =~ '<version>(.+?)</version>'
                    def version = matcher[0][1]
                    env.IMAGE_NAME = "${version}-${BUILD_NUMBER}"
                }
            }
        }
        stage('build app') {
            steps {
                sh 'mvn clean package'
            }
        }
        stage('build and push image') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'aws-jenkins', usernameVariable: 'AWS_ACCESS_KEY_ID', passwordVariable: 'AWS_SECRET_ACCESS_KEY')]) {
                    script {
                        def account = sh(script: 'aws sts get-caller-identity --query Account --output text', returnStdout: true).trim()
                        env.ECR_REGISTRY = "${account}.dkr.ecr.${AWS_REGION}.amazonaws.com"
                        env.IMAGE_REPO = "${env.ECR_REGISTRY}/${APP_NAME}"
                    }
                    sh '''
                        aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $ECR_REGISTRY
                        docker build -t $IMAGE_REPO:$IMAGE_NAME .
                        docker push $IMAGE_REPO:$IMAGE_NAME
                    '''
                }
            }
        }
        stage('deploy') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'aws-jenkins', usernameVariable: 'AWS_ACCESS_KEY_ID', passwordVariable: 'AWS_SECRET_ACCESS_KEY')]) {
                    sh '''
                        aws eks update-kubeconfig --name $CLUSTER --region $AWS_REGION
                        envsubst < kubernetes/deployment.yaml | kubectl apply -f -
                        envsubst < kubernetes/service.yaml | kubectl apply -f -
                        kubectl rollout status deployment/$APP_NAME --timeout=180s
                    '''
                }
            }
        }
        stage('commit version update') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'github-token', usernameVariable: 'GH_USER', passwordVariable: 'GH_PASS')]) {
                    // [skip ci] in the message: add a check for it if you later add a webhook,
                    // so this commit does not start another build.
                    sh '''
                        git config user.email "jenkins@example.com"
                        git config user.name "Jenkins"
                        git add pom.xml
                        git commit -m "ci: version bump [skip ci]"
                        git push "https://${GH_USER}:${GH_PASS}@github.com/${GIT_REPO}.git" HEAD:main
                    '''
                }
            }
        }
    }
}
