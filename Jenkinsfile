pipeline {
    agent any
    tools { maven 'M3' }
    options {
        skipDefaultCheckout(true)
        timestamps()
        timeout(time: 30, unit: 'MINUTES')
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }
    environment {
        NEXUS_URL = 'http://lab7-nexus:8081'
        NEXUS_REPO = 'maven-snapshots'
        SONAR_HOST_URL = 'http://lab7-sonarqube:9000'
    }
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build') {
            steps {
                dir('sample-java-app') { sh 'mvn -B -ntp clean compile' }
            }
        }
        stage('Test') {
            steps {
                dir('sample-java-app') { sh 'mvn -B -ntp test' }
            }
            post {
                always { junit 'sample-java-app/target/surefire-reports/*.xml' }
            }
        }
        stage('SonarQube Analysis') {
            steps {
                dir('sample-java-app') {
                    withCredentials([string(credentialsId: 'sonarqube-token', variable: 'SONAR_TOKEN')]) {
                        sh '''
                            set +x
                            mvn -B -ntp sonar:sonar \
                              -Dsonar.projectKey=devops-lab7 \
                              -Dsonar.projectName="DevOps Lab 7 CI Demo" \
                              -Dsonar.host.url="$SONAR_HOST_URL" \
                              -Dsonar.login="$SONAR_TOKEN" \
                              -Dsonar.qualitygate.wait=true
                        '''
                    }
                }
            }
        }
        stage('Package') {
            steps {
                dir('sample-java-app') {
                    sh 'mvn -B -ntp package -DskipTests'
                    archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
                }
            }
        }
        stage('Publish to Nexus') {
            steps {
                dir('sample-java-app') {
                    withCredentials([usernamePassword(credentialsId: 'nexus-credentials',
                        usernameVariable: 'NEXUS_USERNAME', passwordVariable: 'NEXUS_PASSWORD')]) {
                        configFileProvider([configFile(fileId: 'maven-settings-nexus', variable: 'MAVEN_SETTINGS')]) {
                            sh '''
                                set +x
                                mvn -B -ntp deploy:deploy-file \
                                  -s "$MAVEN_SETTINGS" \
                                  -DpomFile=pom.xml \
                                  -Dfile=target/ci-demo-1.0.0-SNAPSHOT.jar \
                                  -DrepositoryId=nexus \
                                  -Durl="$NEXUS_URL/repository/$NEXUS_REPO/"
                            '''
                        }
                    }
                }
            }
        }
    }
    post {
        success { echo 'BUILD SUCCESS - All six stages passed; artifact published to Nexus.' }
        failure { echo 'BUILD FAILED - Review the stage logs and test results.' }
        always { cleanWs() }
    }
}
