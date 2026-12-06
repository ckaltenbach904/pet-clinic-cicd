pipeline {
    agent any

    tools {
        maven 'mymaven'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build') {
            steps {
                sh 'mvn -B clean package -DskipTests'
            }
        }
        stage('Test') {
            steps {
                sh 'mvn -B test'
            }
        }
        stage('Deploy to Tomcat') {
            steps {
                deploy adapters: [tomcat9(credentialsId: 'tomcat-cred', path: '', url: 'http://localhost:9090/')],
                       contextPath: 'petclinic',
                       war: 'target/petclinic.war'
            }
        }
    }

    post {
        always {
            junit allowEmptyResults: true, testResults: 'target/surefire-reports/*.xml'
        }
        success {
            archiveArtifacts artifacts: 'target/petclinic.war'
            echo 'Deployed! Open 18.223.205.246:9090/petclinic/ in your browser'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}