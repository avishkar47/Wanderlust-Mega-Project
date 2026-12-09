pipeline {
    agent { label 'Node' }
    environment {
        SONAR_HOME = tool "Sonar"
    }
    parameters {
        string(name: 'FRONTEND_DOCKER_TAG', defaultValue: 'v1', description: 'Setting docker image tag for frontend push')
        string(name: 'BACKEND_DOCKER_TAG', defaultValue: 'v1', description: 'Setting docker image tag for backend push')
    }
    stages {
        stage("Validate Parameters") {
            steps {
                script {
                    if (params.FRONTEND_DOCKER_TAG == '' || params.BACKEND_DOCKER_TAG == '') {
                        error("FRONTEND_DOCKER_TAG and BACKEND_DOCKER_TAG must be provided.")
                    }
                }
            }
        }
        stage("Workspace cleanup") {
            steps {
                cleanWs()
            }
        }
        stage('Git: Code Checkout') {
            steps {
                git branch: 'main', credentialsId: 'github-cred', url: 'https://github.com/avishkar47/Wanderlust-Mega-Project.git'
            }
        }
        stage("Trivy: Filesystem scan") {
            steps {
                sh "trivy fs --format table -o trivy-fs-report.txt ."
            }
        }
        stage("OWASP: Dependency check") {
            steps {
                withCredentials([string(credentialsId: 'nvd-api-key', variable: 'NVD_API_KEY')]) {
                    dependencyCheck additionalArguments: "--scan ./ --disableYarnAudit --disableNodeAudit --nvdApiKey ${NVD_API_KEY}", odcInstallation: 'DP-Check'
                }
                dependencyCheckPublisher pattern: '**/dependency-check-report.xml'
            }
        }
        stage("SonarQube: Code Analysis") {
            steps {
                withSonarQubeEnv('sonar-server') {
                    sh '''
                        $SONAR_HOME/bin/sonar-scanner \
                        -Dsonar.projectName=wanderlust \
                        -Dsonar.projectKey=wanderlust
                    '''
                }
            }
        }
        stage("SonarQube: Code Quality Gates") {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: false
                }
            }
        }
        stage('Exporting environment variables') {
            parallel {
                stage("Backend env setup") {
                    steps {
                        dir("Automations") {
                            sh "bash updatebackendnew.sh"
                        }
                    }
                }
                stage("Frontend env setup") {
                    steps {
                        dir("Automations") {
                            sh "bash updatefrontendnew.sh"
                        }
                    }
                }
            }
        }
        stage("Docker: Build Images") {
            steps {
                dir('backend') {
                    sh "docker build -t avishkark47/wanderlust-backend-beta:${params.BACKEND_DOCKER_TAG} ."
                }
                dir('frontend') {
                    sh "docker build -t avishkark47/wanderlust-frontend-beta:${params.FRONTEND_DOCKER_TAG} ."
                }
            }
        }
        stage("Docker: Push to DockerHub") {
            steps {
                withCredentials([usernamePassword(credentialsId: 'docker-cred', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push avishkark47/wanderlust-backend-beta:${BACKEND_DOCKER_TAG}
                        docker push avishkark47/wanderlust-frontend-beta:${FRONTEND_DOCKER_TAG}
                        docker logout
                    '''
                }
            }
        }
    }
    post {
        success {
            archiveArtifacts artifacts: '*.xml', allowEmptyArchive: true, followSymlinks: false
            build job: "wanderlust-cd", parameters: [
                string(name: 'FRONTEND_DOCKER_TAG', value: "${params.FRONTEND_DOCKER_TAG}"),
                string(name: 'BACKEND_DOCKER_TAG', value: "${params.BACKEND_DOCKER_TAG}")
            ]
        }
    }
}
