pipeline {
    agent none
    environment {
        PROJECT = "WELCOME TO Jenkins-Terraform Modules Pipeline"
        TERRAFORM_MODULE_REPO = "https://github.com/hemaswathi2002/terraform_modules_jenkins.git"
    }
    stages {
        stage('For Parallel Stages') {
            parallel {
                stage('Deploy To Development') {
                    agent { label 'DEV' }
                    environment {
                        DEV_AWS_ACCOUNT = "806100285827"
                        DEVDEFAULTAMI = "ami-094f93d71c0c6d548"
                        TERRAFORM_APPLY = "YES" // Set to YES to trigger apply
                        TERRAFORM_DESTROY = "NO" // Set to YES if you want to destroyyyyyyyyyyyyyyyyyyyyyyy
                    }
                    when {
                        branch 'development'
                    }
                    stages {
                        stage('Clone Terraform Modules') {
                            steps {
                                sh 'pwd'
                                sh 'rm -rf terraform_modules_jenkins'
                                sh 'ls -al'
                                sh "git clone ${TERRAFORM_MODULE_REPO} terraform_modules_jenkins"
                                sh 'ls -al terraform_modules_jenkins/development'
                                sh 'find terraform_modules_jenkins/development -name "*.tf"'
                            }
                        }
                        stage('Terraform Init & Plan') {
                            when {
                                expression {
                                    "${env.TERRAFORM_APPLY}" == 'YES'
                                }
                            }
                            steps {
                                dir('terraform_modules_jenkins/development') {  // Navigate to development directory
                                    sh 'terraform init'
                                    sh 'terraform validate'
                                    sh 'terraform plan -var-file=terraform.tfvars'
                                }
                            }
                        }
                        stage('Terraform Apply') {
                            when {
                                expression {
                                    "${env.TERRAFORM_APPLY}" == 'YES'
                                }
                            }
                            steps {
                                dir('terraform_modules_jenkins/development') {
                                    sh 'terraform apply -var-file=terraform.tfvars --auto-approve'
                                }
                            }
                        }
                        stage('Terraform Destroy') {
                            when {
                                expression {
                                    "${env.TERRAFORM_DESTROY}" == 'YES'
                                }
                            }
                            steps {
                                dir('terraform_modules_jenkins/development') {
                                    sh 'terraform init'
                                    sh 'terraform validate'
                                    sh 'terraform destroy -var-file=terraform.tfvars --auto-approve'
                                }
                            }
                        }
                    }
                }

                stage('Deploy To Production') {
                    agent { label 'PROD' }
                    environment {
                        PROD_AWS_ACCOUNT = "806100285827"
                        PRODEFAULTAMI = "ami-094f93d71c0c6d548"
                        TERRAFORM_APPLY = "YES" // Set to YES to trigger apply
                        TERRAFORM_DESTROY = "NO" // Set to YES if you want to destroy
                    }
                    when {
                        branch 'production'
                    }
                    stages {
                        stage('Clone Terraform Modules') {
                            steps {
                                sh 'pwd'
                                sh 'ls -al'
                                sh "git clone ${TERRAFORM_MODULE_REPO} terraform_modules_jenkins"
                                sh 'ls -al terraform_modules_jenkins/production'
                                sh 'find terraform_modules_jenkins/production -name "*.tf"'
                            }
                        }
                        stage('Terraform Init & Plan') {
                            when {
                                expression {
                                    "${env.TERRAFORM_APPLY}" == 'YES'
                                }
                            }
                            steps {
                                dir('terraform_modules_jenkins/production') {  // Navigate to production directory
                                    sh 'terraform init'
                                    sh 'terraform validate'
                                    sh 'terraform plan -var-file=terraform.tfvars'
                                }
                            }
                        }
                        stage('Terraform Apply') {
                            when {
                                expression {
                                    "${env.TERRAFORM_APPLY}" == 'YES'
                                }
                            }
                            steps {
                                dir('terraform_modules_jenkins/production') {
                                    sh 'terraform apply -var-file=terraform.tfvars --auto-approve'
                                }
                            }
                        }
                        stage('Terraform Destroy') {
                            when {
                                expression {
                                    "${env.TERRAFORM_DESTROY}" == 'YES'
                                }
                            }
                            steps {
                                dir('terraform_modules_jenkins/production') {
                                    sh 'terraform destroy -var-file=terraform.tfvars --auto-approve'
                                }
                            }
                        }
                    }
                }
            }
        }
    }
    post {
        success {
            slackSend(color: 'good', message: "Pipeline Successful: ${env.JOB_NAME} ${env.BUILD_NUMBER} ${env.BUILD_URL}") 
        }
        failure {
            slackSend(color: 'danger', message: "Pipeline Failed: ${env.JOB_NAME} ${env.BUILD_NUMBER} ${env.BUILD_URL}") 
        }
        aborted {
            slackSend(color: 'warning', message: "Pipeline Aborted: ${env.JOB_NAME} ${env.BUILD_NUMBER} ${env.BUILD_URL}")
        }
        always {
            echo "I always run."
        }
    }
}
