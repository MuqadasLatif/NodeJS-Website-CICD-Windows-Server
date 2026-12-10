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
        bat '''
        cd /d C:\\inetpub\\NodeJS-Website-CICD-Windows-Server
        set PM2_HOME=C:\\pm2
        set PM2=C:\\Users\\dell\\AppData\\Roaming\\npm\\pm2.cmd
        call %PM2% restart NodeJS-Website-CICD-Windows-Server || call %PM2% start server.js --name NodeJS-Website-CICD-Windows-Server
        '''
    }
}
    
  }


}
