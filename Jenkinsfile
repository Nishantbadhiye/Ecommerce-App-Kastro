
pipeline {
    agent any

    environment {
        NEXUS_REGISTRY = '172.17.112.25:8082'
        NEXUS_IMAGE = "172.17.112.25:8082/ecommerce:${BUILD_NUMBER}" 
    }

    stages {

        stage('Git Checkout') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/Nishantbadhiye/Ecommerce-App-Kastro.git'
            }
        }

        stage('Maven Build') {
            steps {
                sh 'mvn clean package -DskipTests=true'
            }
        }



        stage('SonarQube Analysis') {
    steps {
        withSonarQubeEnv('sonar') {
            sh '''
                mvn sonar:sonar \
                -Dsonar.projectKey=EcommerceApp \
                -Dsonar.projectName=EcommerceApp
            '''
        }
    }
}

        stage('Push Artifact to Nexus') {
            steps {
                nexusArtifactUploader(
                    nexusVersion: 'nexus3',
                    protocol: 'http',
                    nexusUrl: '172.17.112.25:8081',
                    groupId: 'com',
                    version: '0.0.4',
                    repository: 'maven-releases',
                    credentialsId: 'nexus-cred',
                    artifacts: [
                        [
                            artifactId: 'EcommerceApp',
                            classifier: '',
                            file: 'target/EcommerceApp.war',
                            type: 'war'
                        ]
                    ]
                )
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t ${NEXUS_IMAGE} .'
            }
        }

        stage('Push Docker Image to Nexus') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'nexus_passwd',
                        variable: 'NEXUS_PASSWORD'
                    )
                ]) {
                    sh '''
                        echo "$NEXUS_PASSWORD" | docker login "$NEXUS_REGISTRY" \
                            -u admin --password-stdin

                        docker push "$NEXUS_IMAGE"

                        docker logout "$NEXUS_REGISTRY"
                    '''
                }
            }
        }

        stage('Deploy to Container') {
            steps {
                sh '''
                    docker rm -f ecommerce-container || true

                    docker run -d \
                        --name ecommerce-container \
                        -p 8083:8080 \
                        "$NEXUS_IMAGE"
                '''
            }
        }
    }
}
