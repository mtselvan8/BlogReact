
pipeline {
    agent any

    environment {
        AWS_REGION = 'us-east-1'
        AWS_ACCOUNT_ID = '053849129545'
        ECR_REGISTRY = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
        FRONTEND_IMAGE = "${ECR_REGISTRY}/blog-frontend"
        BACKEND_IMAGE = "${ECR_REGISTRY}/blog-backend"
        IMAGE_TAG = "${BUILD_NUMBER}"
        EKS_CLUSTER = 'blog-eks-cluster'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    script {
                        def scannerHome = tool 'SonarScanner'
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                            -Dsonar.projectKey=blogreact \
                            -Dsonar.projectName=BlogReact \
                            -Dsonar.sources=frontend/src,backend/src \
                            -Dsonar.exclusions=**/node_modules/**,**/dist/**,**/build/**,**/coverage/**
                        """
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Build Docker Images') {
            steps {
                sh '''
                    docker build -t $FRONTEND_IMAGE:$IMAGE_TAG ./frontend
                    docker build -t $BACKEND_IMAGE:$IMAGE_TAG ./backend
                '''
            }
        }

        stage('Trivy Scan') {
            steps {
                sh '''
                    trivy image --exit-code 1 --severity CRITICAL $FRONTEND_IMAGE:$IMAGE_TAG
                    trivy image --exit-code 1 --severity CRITICAL $BACKEND_IMAGE:$IMAGE_TAG
                '''
            }
        }

        stage('Push to ECR') {
            steps {
                sh '''
                    aws ecr get-login-password --region $AWS_REGION |
                    docker login --username AWS --password-stdin $ECR_REGISTRY

                    docker push $FRONTEND_IMAGE:$IMAGE_TAG
                    docker push $BACKEND_IMAGE:$IMAGE_TAG
                '''
            }
        }

        stage('Deploy to EKS') {
            steps {
                withCredentials([
                    file(credentialsId: 'mysql-secret-file', variable: 'MYSQL_SECRET'),
                    file(credentialsId: 'backend-secret-file', variable: 'BACKEND_SECRET')
                ]) {
                    sh '''
                        aws eks update-kubeconfig --region $AWS_REGION --name $EKS_CLUSTER

                        kubectl apply -f K8s/namespace.yaml
                        kubectl apply -f "$MYSQL_SECRET" -n blog-app
                        kubectl apply -f "$BACKEND_SECRET" -n blog-app

                        kubectl apply -f K8s/mysql-configmap.yaml
                        kubectl apply -f K8s/mysql-pvc.yaml
                        kubectl apply -f K8s/mysql-service.yaml
                        kubectl apply -f K8s/mysql-statefulset.yaml

                        kubectl apply -f K8s/backend-service.yaml
                        kubectl apply -f K8s/backend-deployment.yaml
                        kubectl set image deployment/backend backend=$BACKEND_IMAGE:$IMAGE_TAG -n blog-app

                        kubectl apply -f K8s/frontend-service.yaml
                        kubectl apply -f K8s/frontend-deployment.yaml
                        kubectl set image deployment/frontend frontend=$FRONTEND_IMAGE:$IMAGE_TAG -n blog-app
                    '''
                }
            }
        }
    }
}
