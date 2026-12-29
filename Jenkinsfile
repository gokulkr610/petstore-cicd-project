pipeline {
    agent any

    tools {
        jdk 'JDK17'
        maven 'Maven3'
    }

    environment {
        SCANNER_HOME = tool 'sonar-scanner'
    }

    stages {

        stage('Clean Workspace') {
            steps {
                cleanWs()
            }
        }

        stage('Checkout SCM') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/gokulkr610/petstore-cicd-project.git'
            }
        }

        stage('Maven Compile') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Maven Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('sonar-server') {
                    sh '''
                        $SCANNER_HOME/bin/sonar-scanner \
                        -Dsonar.projectName=Petshop \
                        -Dsonar.java.binaries=target/classes \
                        -Dsonar.projectKey=Petshop
                    '''
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    waitForQualityGate(
                        abortPipeline: true,
                        credentialsId: 'sonar'
                    )
                }
            }
        }

        stage('Build WAR File') {
            steps {
                sh 'mvn package -DskipTests'

                sh '''
                    echo "Verifying WAR file..."
                    ls -lh target/jpetstore.war
                '''
            }
        }

        stage('Build Docker Image and Deploy') {
            steps {
                dir('Ansible') {
                    withCredentials([
                        usernamePassword(
                            credentialsId: 'dockerhub',
                            usernameVariable: 'DOCKERHUB_USERNAME',
                            passwordVariable: 'DOCKERHUB_TOKEN'
                        )
                    ]) {
                        ansiblePlaybook(
                            installation: 'ansible',
                            inventory: '/etc/ansible/hosts',
                            playbook: 'docker.yaml'
                        )
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Petstore CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'Petstore CI/CD Pipeline failed. Check Console Output.'
        }
    }
}
