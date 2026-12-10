pipeline {
  agent any

  stages {
    stage ('Checkout') {
      steps {
        checkout scm 
      }
    }

    stage ('Install') {
      steps {
        sh 'npm ci'
      }
    }

    stage ('Deploy') {
      steps {
      sh 'cp -r ./* C:/inetpub/NodeJS-Website-CICD-Windows-Server/'
     // sh 'cd "$WORKSPACE" && cp -r ./* C:/inetpub/NodeJS-Website-CICD-Windows-Server/' 
      }
    }

    stage('Start App') {
    steps {
        bat 'cd /d C:\\inetpub\\NodeJS-Website-CICD-Windows-Server && (pm2 restart NodeJS-Website-CICD-Windows-Server || pm2 start server.js --name NodeJS-Website-CICD-Windows-Server)'
    }
}
    
  }


}
