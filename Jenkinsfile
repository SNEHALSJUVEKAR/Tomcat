pipeline {
    agent any  

    tools {
        maven 'Maven'  
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'master', 
                    url: 'https://github.com/SNEHALSJUVEKAR/Tomcat.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'target/*.war', fingerprint: true
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                echo "Cleaning old deployment..."
                rm -rf /opt/tomcat/webapps/MymavenWebApp
                rm -f /opt/tomcat/webapps/MymavenWebApp.war

                echo "Deploying new WAR..."
                cp target/MymavenWebApp.war /opt/tomcat/webapps/
                '''
            }
        }    
    }

    post {
        success {
            echo 'Build and deployment successful!'
        }
        failure {
            echo 'Build failed!'
        }
    }
}
