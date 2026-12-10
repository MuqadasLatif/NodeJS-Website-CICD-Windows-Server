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
        withEnv(['JENKINS_NODE_COOKIE=dontKillMe', 'BUILD_ID=dontKillMe']) {
            bat '''
            cd /d C:\\inetpub\\NodeJS-Website-CICD-Windows-Server
            set PORT=8083
            set PM2_HOME=C:\\pm2
            set PM2=C:\\Users\\dell\\AppData\\Roaming\\npm\\pm2.cmd
            call %PM2% restart Portfolio-nodeJS-deploy --update-env || call %PM2% start server.js --name Portfolio-nodeJS-deploy
            '''
        }
    }
}
}
    
  }



