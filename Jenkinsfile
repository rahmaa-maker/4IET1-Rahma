pipeline {
    agent any

    environment {
        SONAR_TOKEN = credentials('sonar-token')
        IMAGE = 'rahmadjebbi/rahmadjebbi-4iet1-gestionprojets'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build Backend') {
            steps {
                dir('backend') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }
        stage('Test Backend') {
            steps {
                dir('backend') {
                    sh 'mvn test'
                }
            }
        }
        stage('SonarQube Analysis') {
            steps {
                dir('backend') {
                    sh 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=4IET1-Rahma -Dsonar.projectName=4IET1-Rahma -Dsonar.host.url=http://localhost:9000 -Dsonar.token=$SONAR_TOKEN'
                }
            }
        }
        stage('Docker Build') {
            steps {
                dir('backend') {
                    sh 'docker build -t $IMAGE:latest .'
                }
            }
        }
        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
                    sh 'docker push $IMAGE:latest'
                }
            }
        }
        stage('Deploy') {
            steps {
                sh 'docker rm -f spring-app || true'
                sh 'docker run -d --name spring-app --network devops-net -p 8082:8080 -e SPRING_DATASOURCE_URL="jdbc:mysql://mysql-dev:3306/test_db?createDatabaseIfNotExist=true" $IMAGE:latest'
            }
        }
        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true
            }
        }
    }
}
