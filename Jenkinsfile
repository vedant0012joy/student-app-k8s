pipeline {
    agent any 
    stages {
        stage ("pull"){
            steps {
                git branch: 'main', url: 'https://github.com/vedant0012joy/student-app-k8s.git'
            }
        }
         
        stage('Build Backend Image') {
            steps {
                echo 'Building Backend Docker Image'
        
                sh '''
                docker build \
                -t backend-app:${BUILD_NUMBER} \
                -t backend-app:latest \
                ./backend
                '''
            }
        }

         stage ("test"){
            steps {
                echo "code test success"
            }
        }
         stage ("deploy"){
            steps {
                echo "code deploy success"
            }
        }
    }
}
